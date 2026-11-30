# AMRR 0.3 兼容分支中文说明

## 安装

此兼容版适用于 Skyrim SE 1.5.97 的 AMRR 0.3 分段版。用 MO2 安装兼容 DLL，并让它覆盖你原来的 AMRR DLL。INI 的游戏路径是 `Data/SKSE/Plugins/AnimationMotionRevolution.ini`，在 MO2 模组内对应 `SKSE/Plugins/AnimationMotionRevolution.ini`。已有配置可以继续使用。首次配置时可安装发布页的 INI 包，或复制仓库里的 [中文注释 INI](../package/SKSE/Plugins/AnimationMotionRevolution.ini)。

附带 INI 采用上游默认值，默认倍率上限是 **1.0**。如果你旧 INI 的上限为 **1.8**，沿用旧 INI 或在新 INI 中填回 1.8，就能保留原来的最大延伸幅度。修改 INI 后重启游戏。

## AMRR 有什么功能

- **播放自定义根运动。** AMRR 按 HKX 注释读取累计位移和绕垂直轴的旋转关键帧。前冲、后撤、横移和升降都可以由动画定义。
- **分段运动扭曲。** 角色有有效的当前战斗目标时，AMRR 根据目标距离调整该段水平位移的倍率，X、Y 使用同一个倍率，Z 和根旋转沿用动画。角度门限比较的是**本段净移动方向**与目标方向的夹角。该功能只调整距离，NPC 转向由其他游戏逻辑或追踪插件负责。
- **边缘保护。** 对正在攻击、没有垂直根位移的动作，AMRR 检查预测落点的地面支撑。支持判定会考虑角色碰撞体前缘。探测不到支撑时会压掉该次水平步进，之后也不会把挡下的距离一次补回来。
- **兼容分支的修复。** 引擎按位移区间首尾样本之差得到一步位移。起点更新 AMRR 的持久状态，终点只在副本上计算。相邻区间重叠时，下一次起点因而较少被当成整段重播。采样起点本身向后跳仍可触发重置。该改动保留 AMRR 原有的缩放规则及 INI 接口。

进入扭曲段或在段中首次满足条件时，AMRR 根据当前位置、目标和剩余净位移计算倍率。一般会在段内沿用倍率。切到下一段、换目标，或显式距离限制失效后重新满足时，可能重新求值。

```text
计划移动距离 = max(0, 到目标的水平距离 - fStopDistance)
请求倍率 = 计划移动距离 / 段剩余净水平位移长度
实际倍率 = 将请求倍率限制到该段的倍率上下限
```

这里使用**净位移**，即结束位置减起始位置。同一扭曲段如果先退 80、再进 120，计算用的净距离是 40。若该段倍率为 0.25，后撤和前冲会同时缩成 20 和 30。段内方向改为前进也不会自动开始新段。

## INI 参数

| 区段 | 参数 | 默认值 | 作用 |
|---|---|---:|---|
| `EdgeProtection` | `bEnableForAttackAnimations` | `true` | 为攻击中的无垂直根位移动作启用边缘保护。 |
| `EdgeProtection` | `bDebugDraw` | `true` | 允许 Page Down 切换边缘探测显示。只影响显示。 |
| `EdgeProtection` | `fRaycastStartHeight` | `50.0` | 射线起点在预测检测点上方的高度。 |
| `EdgeProtection` | `fRaycastDownwardRange` | `200.0` | 从射线起点向下的**总长度**。默认组合可探到检测点下方约 150 单位。设为 0 会关闭边缘保护。 |
| `EdgeProtection` | `fMinimumHorizontalDelta` | `0.10` | 单次水平步进达到此值时才做边缘探测。 |
| `MotionWarping` | `bEnableForAttackAnimations` | `true` | 允许无显式扭曲控制的攻击使用自动分段扭曲。显式 `animwarp` 仍可独立生效。 |
| `MotionWarping` | `fDefaultMinimumScale` | `0.0` | 默认倍率下限。0 允许贴得太近时将该段水平位移减到零，0.25 至少保留四分之一。 |
| `MotionWarping` | `fDefaultMaximumScale` | `1.0` | 默认倍率上限。1.0 最多达到动作原长度，1.8 最多达到原长度的 180%。 |
| `MotionWarping` | `fDefaultMaximumAngleDegrees` | `60.0` | 默认段净位移方向与目标方向的最大夹角，范围 0–180°。超出时该次求值不启用扭曲。 |
| `MotionWarping` | `fStopDistance` | `0.0` | 计算计划位移时，从目标水平距离扣除的间隔。倍率限制和游戏碰撞都会影响实际停点。显式段也使用此值。 |
| `MotionWarping` | `fMinimumAuthoredDistance` | `1.0` | 段剩余净水平位移低于此值时跳过缩放。显式段也使用此值。 |
| `Debug` | `uLogLevel` | `2` | 0 跟踪，1 调试，2 信息，3 警告，4 错误，5 严重错误，6 关闭。 |

距离均为 Skyrim 世界单位，倍率和角度以外的浮点参数填写非负数。默认倍率下限要小于或等于上限。支持 TrueHUD 调试的构建可用 Page Up 查看扭曲，黄色箭头为原段位移，青色为缩放预测。Page Down 查看边缘保护，两者默认隐藏。

## HKX 注释

注释时间填在 HKX 注释轨道的时间戳字段，单位为动画秒。下表的代码是注释正文。

| 注释 | 作用 |
|---|---|
| `animmotion X Y Z` | 写入该时间点的**累计局部位移**。X 是横向，Y 是前后，正 Y 向前，Z 是升降。需要运动的阶段应放置对应关键帧。 |
| `animrotation 角度` | 写入该时间点绕垂直 Z 轴的旋转关键帧，单位为度。例如从 0 到 45 表示在这两个关键帧间追加 45° 的根旋转。 |
| `animwarp 下限 上限 [最大夹角] [最大距离]` | 从该时间戳开一个显式扭曲段，持续到下一条扭曲控制注释或位移曲线结束。下限和上限为非负数，且下限 ≤ 上限。可选夹角默认 60°，可选最大水平距离默认无限制。填写最大距离时先写夹角。显式段仍需要有效战斗目标和可用的水平位移。 |
| `animwarpend` | 从该时间戳停止扭曲，直到下一条 `animwarp`。等价写法是 `animwarp 1 1`。 |
| `HitFrame`、`Collision_Add…` | 在**没有任何显式控制注释**的动作中作为默认切段点。兼容 `HitFrame.$payload`、`Collision_Add.Node(WEAPON)`，事件名大小写不敏感。同一时间戳的重复边界合并。`preHitFrame` 不算。 |

只要片段有 `animwarp` 或 `animwarpend` 控制词，整段就改用显式时间轴。第一条有效 `animwarp` 之前按原位移走。控制词拼对但参数无效时也会禁用默认扭曲，可在 `AnimationMotionRevolution.log` 查警告。多个显式控制在同一时间戳时，动画数据里靠后的控制生效。

### 示例：先后撤，然后只缩放前冲

| 动画时间 | 注释正文 |
|---:|---|
| 0.00 | `animmotion 0 0 0` |
| 0.40 | `animmotion 0 -80 0` |
| 0.40 | `animwarp 0.25 1 60 300` |
| 1.00 | `animmotion 0 40 0` |
| 1.00 | `animwarpend` |

0.00 到 0.40 秒按原动画后退 80 单位。0.40 到 1.00 秒的原前冲距离为 120 单位。满足目标、角度和距离条件时，前冲以 0.25–1.0 倍缩放，即 30–120 单位。目标距离超过 300 单位时，该段按原位移播放。

[上游 animwarp 规范](animwarp.zh-CN.md)
