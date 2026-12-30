# ble

English | [简体中文](README.zh-CN.md)

Cross-platform BLE GATT central and scanner adapter for Lin (`>=0.22.0-rc.1`) providing 16/32/128-bit UUIDs, a Bluetooth Core Spec AD-structure parser, `ScanFilter`, a validated connection state machine, **`BleAdapter`** DIP trait, **`MockBleAdapter`**, and a **`dynload`** dynamic native shim bridge (`CoreBluetooth` / `BlueZ` / `WinRT`).

## Features

- **UUIDs & AD Parser**: 16/32/128-bit Bluetooth Base UUID expansion, bounds-checked AD-structure parsing (Flags, Service UUIDs, Local Name, TX Power, Manufacturer Data), and `ScanFilter`.
- **GATT Model & State Machine**: Services, characteristics, descriptors, Read/Write/WriteWithoutResponse/Notify/Indicate, ATT MTU negotiation (`23..=517`), and validated connection transitions.
- **`BleAdapter` + `MockBleAdapter`**: Full headless BLE simulation for CI and application tests.
- **Dynamic native bridge (`dynload`)**: Scalar/pointer-only C ABI shim (`NativeBleAdapter`, `LIN_BLE_SHIM_LIB`) with zero hard-linked OS libraries.

## Installation

```toml
[dependencies]
"lin-community/ble" = "^0.1.2"
```

## Benchmarks

Measured with `lin bench --opt speed --samples 5 --time 200ms .` (`Lin 0.22.0-rc.1`, `aarch64-macos`):

| Benchmark | Before (`0.1.1`) | After (`0.1.2`) | Speedup | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchParseAdvPacket` | 2.1 us (16a) | 1.8 us (14a) | 1.17x | 514 B | 14 |
| `BenchBleUuidParse` | 886.1 ns (5a) | 334.8 ns (2a) | 2.65x | 64 B | 2 |

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
