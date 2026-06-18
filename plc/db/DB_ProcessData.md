# DB_ProcessData 工艺数据

## 公共变量

| 变量 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `AutoMode` | Bool | False | 自动模式 |
| `ManualMode` | Bool | False | 手动模式 |
| `ResetCmd` | Bool | False | 复位命令 |
| `EmergencyStop` | Bool | False | 急停状态 |
| `CycleCounter` | DInt | 0 | 产量计数 |

## 时间参数

| 变量 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `T_LoadPosition` | Time | T#5s | 上料定位超时 |
| `T_RobotMove` | Time | T#4s | 机械手移动超时 |
| `T_Grip` | Time | T#2s | 夹爪动作超时 |
| `T_Unload` | Time | T#5s | 下料传送超时 |

## 状态变量

| 变量 | 类型 | 说明 |
| --- | --- | --- |
| `LoadStep` | Int | 上料站状态号 |
| `RobotStep` | Int | 搬运站状态号 |
| `UnloadStep` | Int | 下料站状态号 |
| `AlarmCode` | Int | 当前报警号 |
| `SystemReady` | Bool | 全站可运行 |
