# ble

English | [简体中文](README.zh-CN.md)

Cross-platform BLE GATT central and scanner adapter for Lin providing 16/32/128-bit UUIDs, a Bluetooth Core Spec AD-structure parser, `ScanFilter`, a validated connection state machine, **`BleAdapter`** DIP trait, **`MockBleAdapter`**, and a **`dynload 0.1.5`** dynamic native shim bridge (`CoreBluetooth` / `BlueZ` / `WinRT`).

## Features

- **UUIDs & AD Parser**: 16/32/128-bit Bluetooth Base UUID expansion, bounds-checked AD-structure parsing (Flags, Service UUIDs, Local Name, TX Power, Manufacturer Data), and `ScanFilter`.
- **GATT Model & State Machine**: Services, characteristics, descriptors, Read/Write/WriteWithoutResponse/Notify/Indicate, ATT MTU negotiation (`23..=517`), and validated connection transitions.
- **`BleAdapter` + `MockBleAdapter`**: Full headless BLE simulation for CI and application tests.
- **Dynamic native bridge (`dynload 0.1.5`)**: Scalar/pointer-only C ABI shim (`NativeBleAdapter`, `LIN_BLE_SHIM_LIB`) with zero hard-linked OS libraries.

## Installation

```toml
[dependencies]
"lin-community/ble" = "^0.1.0"
```

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
