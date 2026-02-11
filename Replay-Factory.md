# Replay Factory 回放工厂 介绍
旨在让各位玩家对自己的回放文件拥有完全的掌握权。
---
## 功能介绍   

在 Replay Factory 界面，点击界面上方的Import按钮选择回放导入，修改完成后可点击Export导出，软件会在你回放的目录生成一个"_edited"后缀的修改后的回放文件。


### Mods
支持自定义Mod组合，**没有互斥机制**。   
支持启用的Mod有：   
- Difficuty Reduction: NoFail, Easy, HalfTime   
- Difficuty Increace: Hardrock, SuddenDeath, Perfect, DoubleTime, Nightcore, Flashlight, Hidden, FadeIn   
- Special: Relax, Autopilot(Relax2), SpunOut, TargetPractice, Key(1-9), KeyCoop, Mirror, Random, Autoplay, Cinema, ScoreV2   

注：TargetPractice Mod一旦启用，你的回放将会被 osu!stable 标记为standard模式回放并且即使后来把这个mod关掉也无济于事，目前暂时没有方法还原(骗你的我懒得写)   
对于osu!lazer，客户端内置一套Mod互斥系统，如下：   
- 通用                                                                                                 
  | Mod | 互斥于 |                                                        
  |-----|--------|
  | DoubleTime | HalfTime |
  | HalfTime | DoubleTime |
  | HardRock | Easy |
  | Easy | HardRock |
  | NoFail | SuddenDeath, Perfect |
  | SuddenDeath | NoFail |
  | Perfect | NoFail |
  | Autoplay | Relax, Cinema |
  | Cinema | Autoplay |

- osu!Standard 特有
  | Mod | 互斥于 |
  |-----|--------|
  | Autopilot | SpunOut, Relax, Autoplay, Magnetised, Repel, TouchDevice |
  | SpunOut | Autoplay, Autopilot, TargetPractice |
  | Relax | Autopilot, Magnetised, Alternate, SingleTap |
  | SingleTap | Alternate |
  | Alternate | SingleTap |
  | Hidden | SpinIn, Depth, FreezeFrame |
  | Flashlight | Bloom, Blinds |
  | Blinds | Flashlight |
  | Bloom | Flashlight, NoScope, TouchDevice |
  | Magnetised | Autopilot, Wiggle, Transform, Autoplay, Relax, Repel, Bubbles, Depth |
  | Repel | Autopilot, Wiggle, Transform, Autoplay, Magnetised, Bubbles, Depth |
  | Bubbles | BarrelRoll, Magnetised, Repel |
  | HardRock | Mirror |
  | Mirror | HardRock |
  | TargetPractice | Random, SpunOut, StrictTracking, SuddenDeath, Depth, DifficultyAdjust |

- osu!Taiko 特有
  | Mod | 互斥于 |
  |-----|--------|
  | SingleTap | Autoplay, Relax, Cinema |
  | Random | Swap |
  | Swap | Random |

- osu!Catch 特有
  | Mod | 互斥于 |
  |-----|--------|
  | MovingFast | Autoplay |

- osu!Mania 特有
  | Mod | 互斥于 |
  |-----|--------|
  | Hidden | FadeIn, Cover |
  | FadeIn | Hidden, Cover |
  | Cover | Hidden, FadeIn |
  | Flashlight | Hidden |
  | Key1~Key10 | 所有其他KeyMod |

若你将启用了互斥Mod对的回放使用osu!lazer导入时，游戏会提示 "The score specifies an incompatible set of mods!" 且拒绝导入回放文件。   

### Metadata
支持修改回放文件内记录的:
- Player Name 玩家名
- Timestamp 游玩时间
- Judgements 各个判定等级的数量
- Score 最终成绩
- Max Combo 最大连击数
- Mirror Input 镜像用户的输入操作 (推荐同时启用Mirror镜像谱面)   

每个输入框输入修改完成后请使用回车保存，直接点击其他地方将不会保存修改！  

### Analyze
此功能基于 [Transcendence](https://github.com/adgjl7777777) 的 [VSRG_Total_Analyzer](https://github.com/adgjl7777777/VSRG_Total_Analyzer) 经过C++重写后实现。   
包含2个功能:   
- Press Distribution 离散化按键时长分布   
- Realtime Press 按键行为散点图   

可以用来自我评价分析游玩过程，也可以用来抓外挂程序   

### Repair
包含1个功能
- Fix Beatmap Hash 修复回放文件对应的谱面哈希值   

如果你有一些比较珍贵的回放文件因为谱面哈希值变化(比如歌名，作曲家被改了)，导致osu!无法通过回放文件存储的哈希值找到正确的谱面文件，那么这个功能就是为你量身定做的！只需要选择你想要让这个回放文件对应的谱面文件，软件就会自动帮你修复hash值，让osu!能够正常通过hash值来匹配谱面文件。

### Visualization
此功能基于 [kuit](https://github.com/Keytoyze) 的 [Mania-Replay-Master](https://github.com/Keytoyze/Mania-Replay-Master) 经过C++重写后实现。   
提供5个修改项：
- Block Height 导出视频中note的高度
- Width 导出视频的宽度
- Height 导出视频的高度
- FPS 导出视频的帧率
- Show Holding 显示所有的长按操作 (包括面条长按和空按，将显示为圆点虚线)   

导出的视频将保存在 "游戏根目录/Exports" 文件夹内，视频名字为 Replay 文件名。

## 后记

所有通过 Replay Factory 修改导出的回放都将加入一个隐形水印，无法通过导入osu!后再导出来消除，请注意。