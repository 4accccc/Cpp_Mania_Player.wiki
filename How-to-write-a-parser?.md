# (English) Parser Universal Beatmap Structure Specification

This document describes the unified data structures that all parsers must output. Regardless of the original format, a parser's job is to convert it into the following structures for the game engine.

## BeatmapInfo

The sole output of a parser. Defined in `src/parsers/OsuParser.h`.

```cpp
struct BeatmapInfo {
    // --- Metadata ---
    std::string title;           // Song title
    std::string artist;          // Artist name
    std::string creator;         // Charter / source identifier (e.g. "SDVX", "BMS")
    std::string version;         // Difficulty name (e.g. "EXH", "ANOTHER", "Hard")
    std::string beatmapHash;     // For replay matching, see below

    // --- Audio ---
    std::string audioFilename;   // Audio filename (relative to chart directory)

    // --- Game parameters ---
    int mode = 3;                // Always 3 (mania mode)
    int keyCount;                // Number of keys: 4, 5, 6, 7, 8, 9, 10
    float od = 8.0f;            // Overall Difficulty, affects judgement windows
    float hp = 8.0f;            // HP Drain

    // --- Core data ---
    std::vector<Note> notes;
    std::vector<TimingPoint> timingPoints;
    std::vector<StoryboardSample> storyboardSamples;  // Auto-played sounds (optional)
};
```

## Note

Defined in `src/core/Note.h`. Parsers only need to care about the 4 constructor parameters. All other fields are managed by the engine at runtime.

### Constructor

```cpp
Note(int lane, int64_t time, bool isHold = false, int64_t endTime = 0);
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `lane` | `int` | Lane index, range `[0, keyCount-1]`, left to right |
| `time` | `int64_t` | Note time in milliseconds, relative to audio start |
| `isHold` | `bool` | `false` = tap note, `true` = hold note |
| `endTime` | `int64_t` | Hold note end time (ms). Set to 0 for tap notes |

### Tap Note

```cpp
Note note(2, 1500, false, 0);
// lane=2, time=1500ms, tap note
```

### Hold Note

```cpp
Note note(3, 1500, true, 2200);
// lane=3, starts at 1500ms, ends at 2200ms
```

Constraint: `endTime` must be strictly greater than `time`, otherwise the engine treats it as a tap note.

### Keysound (Optional)

If the original format supports keysounds, populate these fields:

```cpp
note.customIndex = 42;           // Sample index
note.filename = "kick_001.wav";  // Or sample filename
note.volume = 80;                // Volume 0-100
```

Either approach works. `filename` takes priority over `customIndex`. Leave all at default values if keysounds are not needed.

## TimingPoint

Defined in `src/parsers/OsuParser.h`. Describes BPM changes and SV (scroll velocity) changes.

```cpp
struct TimingPoint {
    double time;                  // Time (milliseconds)
    double beatLength;            // Duration per beat (ms) = 60000.0 / BPM
    bool uninherited;             // true = BPM change, false = SV change
    double effectiveBeatLength;   // For SV calculation; set equal to beatLength for BPM points
    int volume = 100;             // Default volume percentage
};
```

### BPM Change Point

```cpp
TimingPoint tp;
tp.time = 0.0;
tp.beatLength = 60000.0 / 155.0;  // BPM=155 -> beatLength ~= 387.1ms
tp.uninherited = true;
tp.effectiveBeatLength = tp.beatLength;
tp.volume = 100;
```

Most non-osu! formats only have BPM changes, no SV. In that case all TimingPoints should have `uninherited = true`.

### Minimum Requirement

`timingPoints` must contain at least one element (the initial BPM). If the original format has no BPM information, use a reasonable default (e.g. 120 BPM).

## beatmapHash

Used for replay file matching. Rules:

| Case | Hash format | Example |
|------|-------------|---------|
| One file, one difficulty | `MD5(file)` | `"a1b2c3d4..."` |
| One file, multiple difficulties | `MD5(file):diffIndex` | `"a1b2c3d4...:2"` |

```cpp
// Single difficulty per file (most formats)
info.beatmapHash = OsuParser::calculateMD5(path);

// Multiple difficulties per file (O2Jam, IIDX, StepMania)
info.beatmapHash = OsuParser::calculateMD5(path) + ":" + std::to_string(diffIdx);
```

## Note Sorting

Parsers must sort notes by time before returning:

```cpp
std::sort(info.notes.begin(), info.notes.end(),
    [](const Note& a, const Note& b) { return a.time < b.time; });
```

## Complete parse() Template

```cpp
bool XxxParser::parse(const std::string& path, BeatmapInfo& info) {
    std::ifstream file(path);
    if (!file.is_open()) return false;

    // 1. Set fixed parameters
    info.mode = 3;
    info.keyCount = 6;       // Determine from format
    info.od = 8.0f;
    info.hp = 8.0f;

    // 2. Fill metadata (from SongDB lookup or parsed from file)
    info.title = "...";
    info.artist = "...";
    info.creator = "XXX";    // Source identifier
    info.version = "Hard";   // Difficulty name
    info.audioFilename = "audio.ogg";

    // 3. Parse BPM -> timingPoints
    TimingPoint tp;
    tp.time = 0.0;
    tp.beatLength = 60000.0 / bpm;
    tp.uninherited = true;
    tp.effectiveBeatLength = tp.beatLength;
    tp.volume = 100;
    info.timingPoints.push_back(tp);

    // 4. Parse notes
    //    Convert original time units to milliseconds
    //    Map original channel numbers to lane [0, keyCount-1]
    for (...) {
        int lane = channelToLane(rawChannel);
        int64_t timeMs = convertToMs(rawTime);

        if (isHoldNote) {
            int64_t endMs = convertToMs(rawEndTime);
            info.notes.emplace_back(lane, timeMs, true, endMs);
        } else {
            info.notes.emplace_back(lane, timeMs, false, 0);
        }
    }

    // 5. Sort
    std::sort(info.notes.begin(), info.notes.end(),
        [](const Note& a, const Note& b) { return a.time < b.time; });

    // 6. Hash
    info.beatmapHash = OsuParser::calculateMD5(path);

    return !info.notes.empty();
}
```

## Game.cpp Integration Checklist

All locations that need modification when adding a new format:

```
Game.h
  └─ Add entry to BeatmapSource enum

Game.cpp (in order of appearance)
  ├─ #include "XxxParser.h"
  ├─ bool isXxx = ...                          (format detection, ~line 644)
  ├─ XxxParser::parse(actualPath, beatmap)     (load path 1)
  ├─ bool isXxx = ...                          (format detection, ~line 1470)
  ├─ XxxParser::parse(actualPath, beatmap)     (load path 2)
  ├─ sourceLabel = "XXX"                       (song select source label)
  ├─ Generate Video: ext == ".xxx"             (video generation)
  ├─ hasBeatmapFiles lambda: ext == ".xxx"     (folder scan recognition)
  ├─ scanSongsFolder: create DifficultyInfo    (scan-time difficulty parsing)
  ├─ Metadata reading: title, artist, audioPath, backgroundPath
  └─ sourceToString: "XXX"                     (cache serialization)
```
----
# (中文) Parser 通用谱面结构规范

本文档描述所有 Parser 最终输出的统一数据结构。无论原始格式是什么，解析器的职责是将其转换为以下结构，交给游戏引擎处理。

## BeatmapInfo

Parser 的唯一输出。定义在 `src/parsers/OsuParser.h`。

```cpp
struct BeatmapInfo {
    // --- 元数据 ---
    std::string title;           // 歌曲标题
    std::string artist;          // 艺术家
    std::string creator;         // 谱师 / 来源标识（如 "SDVX", "BMS"）
    std::string version;         // 难度名称（如 "EXH", "ANOTHER", "Hard"）
    std::string beatmapHash;     // 用于 replay 匹配，见下文

    // --- 音频 ---
    std::string audioFilename;   // 音频文件名（相对于谱面所在目录）

    // --- 游戏参数 ---
    int mode = 3;                // 固定填 3（mania 模式）
    int keyCount;                // 键数：4, 5, 6, 7, 8, 9, 10
    float od = 8.0f;            // Overall Difficulty，影响判定窗口
    float hp = 8.0f;            // HP Drain

    // --- 核心数据 ---
    std::vector<Note> notes;
    std::vector<TimingPoint> timingPoints;
    std::vector<StoryboardSample> storyboardSamples;  // 自动播放音效（可选）
};
```

## Note

定义在 `src/core/Note.h`。Parser 只需要关心构造函数的 4 个参数，其余字段由引擎在运行时管理。

### 构造

```cpp
Note(int lane, int64_t time, bool isHold = false, int64_t endTime = 0);
```

| 参数 | 类型 | 说明 |
|------|------|------|
| `lane` | `int` | 轨道编号，范围 `[0, keyCount-1]`，从左到右 |
| `time` | `int64_t` | 音符时间，单位毫秒，相对于音频开头 |
| `isHold` | `bool` | `false` = 普通音符（tap），`true` = 长条（hold） |
| `endTime` | `int64_t` | 长条结束时间（毫秒）。普通音符填 0 |

### 普通音符

```cpp
Note note(2, 1500, false, 0);
// lane=2, time=1500ms, 普通音符
```

### 长条

```cpp
Note note(3, 1500, true, 2200);
// lane=3, 从 1500ms 开始, 到 2200ms 结束
```

约束：`endTime` 必须严格大于 `time`，否则引擎当普通音符处理。

### Keysound（可选）

如果原始格式支持 keysound，填充以下字段：

```cpp
note.customIndex = 42;           // 样本索引
note.filename = "kick_001.wav";  // 或样本文件名
note.volume = 80;                // 音量 0-100
```

两种方式任选其一。`filename` 优先于 `customIndex`。不需要 keysound 时全部保持默认值即可。

## TimingPoint

定义在 `src/parsers/OsuParser.h`。描述 BPM 变化和 SV（滚动速度）变化。

```cpp
struct TimingPoint {
    double time;                  // 时间（毫秒）
    double beatLength;            // 每拍时长（毫秒）= 60000.0 / BPM
    bool uninherited;             // true = BPM 变化点, false = SV 变化点
    double effectiveBeatLength;   // SV 计算用，BPM 点填与 beatLength 相同
    int volume = 100;             // 默认音量百分比
};
```

### BPM 变化点

```cpp
TimingPoint tp;
tp.time = 0.0;
tp.beatLength = 60000.0 / 155.0;  // BPM=155 → beatLength≈387.1ms
tp.uninherited = true;
tp.effectiveBeatLength = tp.beatLength;
tp.volume = 100;
```

大多数非 osu! 格式只有 BPM 变化，没有 SV。这种情况下所有 TimingPoint 都是 `uninherited = true`。

### 最低要求

`timingPoints` 至少要有一个元素（初始 BPM）。如果原始格式没有 BPM 信息，给一个合理的默认值（如 120 BPM）。

## beatmapHash

用于 replay 文件匹配。规则：

| 情况 | Hash 格式 | 示例 |
|------|-----------|------|
| 单文件单难度 | `MD5(文件)` | `"a1b2c3d4..."` |
| 单文件多难度 | `MD5(文件):难度索引` | `"a1b2c3d4...:2"` |

```cpp
// 单文件单难度（大多数格式）
info.beatmapHash = OsuParser::calculateMD5(path);

// 单文件多难度（O2Jam, IIDX, StepMania）
info.beatmapHash = OsuParser::calculateMD5(path) + ":" + std::to_string(diffIdx);
```

## notes 排序

Parser 返回前必须按时间排序：

```cpp
std::sort(info.notes.begin(), info.notes.end(),
    [](const Note& a, const Note& b) { return a.time < b.time; });
```

## 完整的 parse() 模板

```cpp
bool XxxParser::parse(const std::string& path, BeatmapInfo& info) {
    std::ifstream file(path);
    if (!file.is_open()) return false;

    // 1. 设置固定参数
    info.mode = 3;
    info.keyCount = 6;       // 根据格式确定
    info.od = 8.0f;
    info.hp = 8.0f;

    // 2. 填充元数据（从 SongDB 查表或从文件解析）
    info.title = "...";
    info.artist = "...";
    info.creator = "XXX";    // 来源标识
    info.version = "Hard";   // 难度名
    info.audioFilename = "audio.ogg";

    // 3. 解析 BPM → timingPoints
    TimingPoint tp;
    tp.time = 0.0;
    tp.beatLength = 60000.0 / bpm;
    tp.uninherited = true;
    tp.effectiveBeatLength = tp.beatLength;
    tp.volume = 100;
    info.timingPoints.push_back(tp);

    // 4. 解析音符 → notes
    //    将原始格式的时间单位转换为毫秒
    //    将原始格式的通道编号映射为 lane [0, keyCount-1]
    for (...) {
        int lane = channelToLane(rawChannel);
        int64_t timeMs = convertToMs(rawTime);

        if (isHoldNote) {
            int64_t endMs = convertToMs(rawEndTime);
            info.notes.emplace_back(lane, timeMs, true, endMs);
        } else {
            info.notes.emplace_back(lane, timeMs, false, 0);
        }
    }

    // 5. 排序
    std::sort(info.notes.begin(), info.notes.end(),
        [](const Note& a, const Note& b) { return a.time < b.time; });

    // 6. Hash
    info.beatmapHash = OsuParser::calculateMD5(path);

    return !info.notes.empty();
}
```

## Game.cpp 集成点速查

新增一个格式需要改动的所有位置：

```
Game.h
  └─ BeatmapSource 枚举加一项

Game.cpp（按出现顺序）
  ├─ #include "XxxParser.h"
  ├─ bool isXxx = ...                          (格式检测，约 line 644)
  ├─ XxxParser::parse(actualPath, beatmap)     (加载路径 1)
  ├─ bool isXxx = ...                          (格式检测，约 line 1470)
  ├─ XxxParser::parse(actualPath, beatmap)     (加载路径 2)
  ├─ sourceLabel = "XXX"                       (选歌界面来源标签)
  ├─ Generate Video: ext == ".xxx"             (视频生成)
  ├─ hasBeatmapFiles lambda: ext == ".xxx"     (文件夹扫描识别)
  ├─ scanSongsFolder: 创建 DifficultyInfo      (扫描时解析难度)
  ├─ 元数据读取: title, artist, audioPath, backgroundPath
  └─ sourceToString: "XXX"                     (缓存序列化)
```