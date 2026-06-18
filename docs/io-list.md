# I/O 点表

## 上料站 PLC

| 地址 | 名称 | 类型 | 说明 |
| --- | --- | --- | --- |
| I0.0 | `Load_PartSensor` | DI | 来料检测 |
| I0.1 | `Load_AtPickPos` | DI | 物料到取料位 |
| I0.2 | `Load_StopperBack` | DI | 挡料气缸退回到位 |
| I0.3 | `Load_StopperForward` | DI | 挡料气缸伸出到位 |
| Q0.0 | `Load_ConvRun` | DO | 上料传送带运行 |
| Q0.1 | `Load_StopperExtend` | DO | 挡料气缸伸出 |
| Q0.2 | `Load_StopperRetract` | DO | 挡料气缸退回 |

## 搬运站 PLC

| 地址 | 名称 | 类型 | 说明 |
| --- | --- | --- | --- |
| I0.0 | `Robot_Home` | DI | 机械手原点 |
| I0.1 | `Robot_AtLoad` | DI | 到上料位 |
| I0.2 | `Robot_AtUnload` | DI | 到下料位 |
| I0.3 | `Lift_Up` | DI | 升降上到位 |
| I0.4 | `Lift_Down` | DI | 升降下到位 |
| I0.5 | `Gripper_OpenFb` | DI | 夹爪打开反馈 |
| I0.6 | `Gripper_CloseFb` | DI | 夹爪夹紧反馈 |
| Q0.0 | `Robot_MoveLoad` | DO | 移动到上料位 |
| Q0.1 | `Robot_MoveUnload` | DO | 移动到下料位 |
| Q0.2 | `Robot_MoveHome` | DO | 回原点 |
| Q0.3 | `Lift_DownCmd` | DO | 升降下降 |
| Q0.4 | `Lift_UpCmd` | DO | 升降上升 |
| Q0.5 | `Gripper_Open` | DO | 夹爪打开 |
| Q0.6 | `Gripper_Close` | DO | 夹爪夹紧 |

## 下料站 PLC

| 地址 | 名称 | 类型 | 说明 |
| --- | --- | --- | --- |
| I0.0 | `Unload_PosFree` | DI | 下料位空闲 |
| I0.1 | `Unload_PartArrived` | DI | 物料到位 |
| I0.2 | `Storage_Full` | DI | 仓位满 |
| Q0.0 | `Unload_ConvRun` | DO | 下料传送带运行 |
| Q0.1 | `Unload_Stopper` | DO | 下料挡停 |

## 公共信号

| 地址 | 名称 | 类型 | 说明 |
| --- | --- | --- | --- |
| I1.0 | `EmergencyStop` | DI | 急停 |
| I1.1 | `AutoMode` | DI | 自动模式 |
| I1.2 | `ManualMode` | DI | 手动模式 |
| I1.3 | `ResetButton` | DI | 复位按钮 |
