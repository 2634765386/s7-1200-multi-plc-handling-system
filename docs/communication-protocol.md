# PLC 间通信协议

## 1. 通信方式

推荐使用 PROFINET 工业以太网连接三台 S7-1200 PLC。工程实现时可采用以下方式之一：

- S7 通信 PUT/GET：适合教学和实验项目，配置简单。
- I-Device：适合 PROFINET IO 方式的数据交换。
- Modbus TCP：适合跨品牌设备通信。

本项目以“状态字 + 命令字 + 握手位”的方式描述通信协议，便于迁移到不同通信实现。

## 2. 通信数据区

### 上料站发送给搬运站

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `Load_Ready` | Bool | 上料站无故障且可运行 |
| `Load_Request` | Bool | 物料已定位，请求取料 |
| `Load_Fault` | Bool | 上料站故障 |
| `Load_StatusWord` | Word | 上料站状态字 |

### 搬运站发送给上料站

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `Robot_Ready` | Bool | 搬运站空闲且可取料 |
| `Pick_Done` | Bool | 取料完成 |
| `Robot_Busy` | Bool | 搬运站动作中 |
| `Robot_Fault` | Bool | 搬运站故障 |

### 下料站发送给搬运站

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `Unload_Ready` | Bool | 下料位空闲，可放料 |
| `Cycle_Done` | Bool | 下料确认完成 |
| `Unload_Fault` | Bool | 下料站故障 |
| `Unload_StatusWord` | Word | 下料站状态字 |

### 搬运站发送给下料站

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `Place_Request` | Bool | 搬运站准备放料 |
| `Place_Done` | Bool | 放料完成 |
| `Robot_Fault` | Bool | 搬运站故障 |

## 3. 握手流程

1. 上料站检测到物料并定位后置位 `Load_Request`。
2. 搬运站检测到 `Load_Request` 且自身 `Robot_Ready`，开始取料。
3. 搬运站夹取完成后置位 `Pick_Done`。
4. 上料站收到 `Pick_Done` 后复位 `Load_Request`，准备下一件物料。
5. 搬运站移动到下料位，等待 `Unload_Ready`。
6. 下料站空闲时置位 `Unload_Ready`。
7. 搬运站放料完成后置位 `Place_Done`。
8. 下料站确认物料到位后置位 `Cycle_Done`。
9. 搬运站收到 `Cycle_Done` 后复位本轮流程并回原点。

## 4. 通信异常处理

- 超过设定时间未收到对方状态刷新，触发 `CommTimeout`。
- 任一站点 `Fault` 置位时，全站自动流程暂停。
- 通信恢复后必须人工复位，避免设备突然启动。
