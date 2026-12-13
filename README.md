# VOFA Scope Tools

## 工具列表

| 工具 | 作用 | 链接 |
| --- | --- | --- |
| JustFloat Web 示波器 | 浏览器里的多通道示波器：通过 USB 串口、BLE 蓝牙或 WebSocket 接收数据，解析 JustFloat / FireWater 协议并实时绘图，支持数据导出与波形分析 | [在线使用](https://gold-rsc.github.io/justfloat-web-oscilloscope/) · [源码](https://github.com/Gold-RsC/justfloat-web-oscilloscope) |
| WS63 UART1 ↔ BLE 透传固件 | 基于海思 Hi3863（WS63），在 UART1 与 BLE GATT 特征之间双向透传，让没有蓝牙的板子通过 BLE 把串口数据发出去 | [源码](https://github.com/Gold-RsC/WS63_uart1_ble_bridge) |

## 配合使用

```text
电源板 ──UART1──> WS63 ──BLE──> 浏览器（JustFloat Web 示波器）
```

- 有线：电源板接 USB-TTL，网页示波器连接方式选「串口」。
- 无线：烧录 WS63 固件后，网页示波器连接方式选「蓝牙」，服务 UUID 填 `abcd`、特征 UUID 填 `cdef`，设备名 `WS63-UART1`。

## 数据格式

示波器兼容 VOFA+ 的两种数据格式：

- **JustFloat**：N 个 float32（小端）+ 帧尾 `00 00 80 7F`，最多 8 通道；
- **FireWater**：文本 `ch0,ch1,...,chN\n`。

具体用法、接线和编译步骤见各仓库 README。
