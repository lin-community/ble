# ble

[English](README.md) | 简体中文

面向 Lin 的跨平台 BLE GATT 中心设备与扫描适配器，提供 16/32/128 位 UUID、蓝牙 Core Spec AD 结构解析器、`ScanFilter`、连接状态机、**`BleAdapter`** 依赖倒置抽象、**`MockBleAdapter`**，以及基于 **`dynload 0.1.5`** 的 `CoreBluetooth` / `BlueZ` / `WinRT` 动态原生桥。

## 特性

- **UUID 与广播包解析**：支持 16/32/128 位蓝牙基础 UUID 展开、边界安全的 AD 结构解析（Flags、服务 UUID、本地名、TX Power、厂商数据）与 `ScanFilter`。
- **GATT 模型与状态机**：支持服务、特征、描述符、Read/Write/WriteWithoutResponse/Notify/Indicate、ATT MTU 协商（`23..=517`）与合法状态转移校验。
- **`BleAdapter` 与 `MockBleAdapter`**：无硬件依赖的确定性 BLE 模拟器，便于测试上层协议栈。
- **动态原生桥（`dynload 0.1.5`）**：标量/指针 C ABI（`NativeBleAdapter`，`LIN_BLE_SHIM_LIB`），无硬链接 OS 库依赖。

## 安装

```toml
[dependencies]
"lin-community/ble" = "^0.1.0"
```

## 许可证

采用 Apache License 2.0 许可证，详见 [LICENSE](LICENSE)。
