# 状态机设计

## 上料站状态

| 状态号 | 名称 | 动作 | 跳转条件 |
| --- | --- | --- | --- |
| 0 | Idle | 等待启动 | 自动模式且无故障 |
| 10 | WaitPart | 上料传送带运行 | 检测到来料 |
| 20 | PositionPart | 挡料定位 | 物料到取料位 |
| 30 | RequestPick | 发送取料请求 | 搬运站 Ready |
| 40 | WaitPickDone | 等待取料完成 | 收到 Pick_Done |
| 50 | ResetLoad | 复位请求信号 | 请求信号清除 |
| 900 | Fault | 停止输出 | 人工复位 |

## 搬运站状态

| 状态号 | 名称 | 动作 | 跳转条件 |
| --- | --- | --- | --- |
| 0 | Idle | 等待取料请求 | Load_Request 且 Robot_Ready |
| 10 | MoveToLoad | 移动到上料位 | 到上料位 |
| 20 | LiftDownPick | 升降下降 | 下降到位 |
| 30 | GripPart | 夹爪夹紧 | 夹紧反馈 |
| 40 | LiftUpPart | 升降上升 | 上升到位 |
| 50 | MoveToUnload | 移动到下料位 | 到下料位且 Unload_Ready |
| 60 | LiftDownPlace | 升降下降 | 下降到位 |
| 70 | ReleasePart | 夹爪打开 | 打开反馈 |
| 80 | LiftUpEmpty | 升降上升 | 上升到位 |
| 90 | ReturnHome | 回原点 | 原点到位 |
| 100 | CycleDone | 等待下料确认 | Cycle_Done |
| 900 | Fault | 停止输出 | 人工复位 |

## 下料站状态

| 状态号 | 名称 | 动作 | 跳转条件 |
| --- | --- | --- | --- |
| 0 | Idle | 等待放料请求 | Place_Request |
| 10 | ReadyToReceive | 置位 Unload_Ready | 下料位空闲 |
| 20 | WaitPlaceDone | 等待放料完成 | Place_Done |
| 30 | TransferOut | 下料传送带运行 | 物料到仓位 |
| 40 | CycleDone | 发送完成确认 | 搬运站复位 Place_Done |
| 900 | Fault | 停止输出 | 人工复位 |

## 状态机设计原则

- 每个状态只做一类动作，便于调试。
- 所有动作必须有跳转条件或超时保护。
- 状态切换只在一个位置完成，避免多处写状态号。
- 故障状态统一进入 900，复位后回到 Idle。
