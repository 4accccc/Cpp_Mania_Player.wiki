# Replay Factory 回放工厂 介绍
旨在为各位玩家对自己的回放文件拥有完全的掌握权。
## 功能介绍
### Mods
支持自定义Mod组合，**没有互斥机制**。   
支持启用的Mod有：   
- Difficuty Reduction: NoFail, Easy, HalfTime   
- Difficuty Increace: Hardrock, SuddenDeath, Perfect, DoubleTime, Nightcore, Flashlight, Hidden, FadeIn   
- Special: Relax, Autopilot(Relax2), SpunOut, TargetPractice, Key(1-9), KeyCoop, Mirror, Random, Autoplay, Cinema, ScoreV2   


注：对于osu!lazer，客户端内置一套Mod互斥系统，如下：   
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

- osu!Mania 特有
  | Mod | 互斥于 |
  |-----|--------|
  | Hidden | FadeIn, Cover |
  | FadeIn | Hidden, Cover |
  | Cover | Hidden, FadeIn |
  | Flashlight | Hidden |
  | Key1~Key10 | 所有其他KeyMod |

- osu!Catch 特有
  | Mod | 互斥于 |
  |-----|--------|
  | MovingFast | Autoplay |