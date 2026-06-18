# DB_CommMap 通信映射

该数据块用于描述 PLC 间通信变量。实际 TIA Portal 工程中可按 Word/Bool 方式建立全局 DB，并映射到 PUT/GET、I-Device 或 Modbus TCP 数据区。

## Load PLC -> Robot PLC

| 变量 | 类型 | 说明 |
| --- | --- | --- |
| `Load_Ready` | Bool | 上料站可运行 |
| `Load_Request` | Bool | 取料请求 |
| `Load_Fault` | Bool | 上料站故障 |
| `Load_Heartbeat` | Bool | 上料站心跳 |
| `Load_StatusWord` | Word | 上料站状态字 |

## Robot PLC -> Load PLC

| 变量 | 类型 | 说明 |
| --- | --- | --- |
| `Robot_Ready` | Bool | 搬运站可取料 |
| `Robot_Busy` | Bool | 搬运站动作中 |
| `Pick_Done` | Bool | 取料完成 |
| `Robot_Fault` | Bool | 搬运站故障 |
| `Robot_StatusWord` | Word | 搬运站状态字 |

## Unload PLC -> Robot PLC

| 变量 | 类型 | 说明 |
| --- | --- | --- |
| `Unload_Ready` | Bool | 下料站可接收 |
| `Cycle_Done` | Bool | 本轮下料完成 |
| `Unload_Fault` | Bool | 下料站故障 |
| `Unload_Heartbeat` | Bool | 下料站心跳 |
| `Unload_StatusWord` | Word | 下料站状态字 |
