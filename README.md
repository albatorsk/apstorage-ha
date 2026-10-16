# APstorage Modbus — Home Assistant Custom Integration

[![Open your Home Assistant instance and open this repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=albatorsk&repository=apstorage-ha&category=integration)

A comprehensive Home Assistant custom integration for **APstorage ELS-11.4 and ELT-12** battery systems, supporting Modbus TCP and RTU communication with real-time monitoring and control.

> **⚠️ COMPATIBILITY:** This integration is intended for **APstorage ELT-12** and may also work with **ELS-11.4**. Other APstorage models may have different register mappings and may not work correctly with this integration.

> **⚠️ TEST STATUS:** This integration has been tested with **Modbus TCP** on an **APstorage ELT-12** in a real Home Assistant environment. **ELS-11.4 has not been validated yet**, although it is expected to use the same register map. Most entities appear to report sensible values, but some registers and entity mappings may still need validation against specific installations.

> **⚠️ AI-GENERATED:** This integration was AI-generated and then validated on an **APstorage ELT-12** setup. Please review behavior in your environment before relying on it in production.

> **⚠️ OPERATIONAL LIMITATION:** When Modbus is enabled on the APstorage PCS, local "System mode" operation is unavailable and the battery remains in Standby (**HOLDING**) mode until it has been configured to charge or discharge. If you want to retain regular system mode functionality on the PCS while still integrating it in Home Assistant, check out my APstorage BLE integration here: https://github.com/albatorsk/apstorage-ble


## Overview

This integration exposes APstorage ELS-11.4 and ELT-12 battery system metrics as Home Assistant sensors, including:
- Battery state (voltage, current, power, SoC, SoH)
- Temperatures (battery and PCS)
- Energy tracking (daily and cumulative)
- 3-phase grid power monitoring
- Device alarms and heartbeat

## Installation

### HACS (Recommended)

1. Open HACS in your Home Assistant instance
2. Click on "Integrations"
3. Click the three dots menu in the top right corner
4. Select "Custom repositories"
5. Add this repository URL: `https://github.com/albatorsk/apstorage-ha`
6. Select category: "Integration"
7. Click "Add"
8. Find "APstorage Modbus" in the integration list
9. Click "Download"
10. Restart Home Assistant

### Configuration

After installation, configure the integration through the Home Assistant UI:

1. Go to **Settings** → **Devices & Services**
2. Click **"+ Add Integration"**
3. Search for **"APstorage"**
4. Follow the configuration wizard:
    - Select connection type (TCP or RTU)
    - For TCP, enter the device IP address or hostname
    - For RTU, choose a detected serial port or enter the USB serial device path such as `/dev/ttyUSB0`
    - Configure connection parameters (port or baud rate)
    - Set polling interval (default: 60 seconds)

All APstorage sensors will be created automatically and appear under your devices.

## Features

✅ **Compatible Models** – APstorage ELS-11.4 and ELT-12  
✅ **Modbus TCP/RTU Support** – flexible connection types  
✅ **70+ Sensors** – voltage, current, power, temperatures, energy, alarms, etc.  
✅ **Binary Sensors** – individual alarm monitoring (33 alarm bits)  
✅ **Real-time Updates** – configurable polling interval (default 60s)  
✅ **Scale Factors** – voltage/current/power properly scaled  
✅ **Status Enumerations** – readable charge status values  
✅ **Device Info** – automatic manufacturer, model, serial number detection  

## Supported Sensors

All sensors are created automatically from register mapping:

| Sensor | Address | Unit | Device Class |
|--------|---------|------|--------------|
| Battery Voltage | 40134 | V | voltage |
| DC Current | 40114 | A | current |
| Battery Power | 40117 | W | power |
| State of Charge | 40081 | % | battery |
| State of Health | 40083 | % | - |
| Battery Temperature | 40156 | °C | temperature |
| PCS Temperature | 40157 | °C | temperature |
| Active Power Phases A/B/C | 40135-40137 | W | power |
| Daily Charge/Discharge Energy | 40146-40147 | kWh | energy |
| Grid Power Phases A/B/C | 40153-40155 | W | power |

See [full sensor list](custom_components/apstorage/README.md#exposed-sensors) in integration README.

## Configuration Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `host` | string | - | IP address (TCP) or serial port (RTU) |
| `port` | int | 502 | Modbus TCP port |
| `unit` | int | 1 | Modbus unit ID |
| `connection_type` | string | tcp | `tcp` or `rtu` |
| `baudrate` | int | 9600 | Serial baud rate (RTU only) |
| `scan_interval` | int | 60 | Polling interval in seconds |
| `connection_max_age_seconds` | int | 480 | TCP connection recycle interval in seconds (`0` disables recycling) |
| `register_address_offset` | int | 0 | Modbus register offset (`0` direct, `-1` for 0-based wire addressing) |

## Architecture

```
Home Assistant
    └── APstorage Integration (custom_components/apstorage)
        ├── __init__.py          (coordinator, Modbus client)
        ├── sensor.py            (sensor platform)
        ├── const.py             (register definitions, scales)
        ├── manifest.json        (metadata)
        └── strings.json         (i18n, config schema)
```

The integration uses **async-safe Modbus polling** with a coordinator pattern:
- `APstorageModbusClient` – Modbus TCP/RTU communication
- `APstorageCoordinator` – async polling with error handling
- `APstorageRegisterSensor` – Home Assistant sensor entities

## Modbus Register Reference

All registers are from the official APstorage Modbus documentation for ELS-11.4 and ELT-12 models. Register mappings may differ for other APstorage models.

Example register (Battery Voltage, address 40134):
- **Address:** 40134 (holding register)
- **Type:** uint16 (unsigned 16-bit)
- **Scale:** 0.1 (raw value × 0.1)
- **Unit:** V (volts)
- **Device Class:** voltage

## Scale Factor Calculation

Some registers require applying a scale factor from a separate register.

**Example:**
If SoC = 856 and SoC_SF = -1, then:

    SoC = 856 × 10^-1 = 85.6 (%)

**Another example:**
If SoH = 100 and SoH_SF = 0, then:

    SoH = 100 × 10^0 = 100

## Modbus Query Example

To read SoH (register 0x9C93) from device address 0x01, send:

    0x01 0x03 0x9C 0x93 0x00 0x01 0x5A 0x77

- 0x01: device address
- 0x03: function code
- 0x9C 0x93: starting register address
- 0x00 0x01: number of registers
- 0x5A 0x77: CRC

A response might be:

    0x01 0x03 0x02 0x00 0x64 0xB9 0xAF

- 0x00 0x64: value of register 0x9C93 (100 decimal)
- SoH_SF = 0, so SoH = 100 × 10⁰ = 100

## Troubleshooting

### Connection Refused
```bash
# Test TCP connection
nc -zv 192.168.1.50 502

# Test serial port
ls -la /dev/ttyUSB0
```

### No Sensors Created
- Verify Modbus device responds with external client
- Confirm register addresses match APstorage documentation

### RTU Serial Issues
- Match device baud rate (usually 9600)
- Verify cable and adapter

## Development

### Run Tests
```bash
python -m pytest tests/test_apstorage.py -v
```

### Add Custom Registers
Edit `custom_components/apstorage/const.py`:
```python
APSTORAGE_REGISTERS = {
    40134: ("Battery Voltage", 1, "uint16", 0.1, "V", "voltage"),
    # Format: address -> (name, register_count, type, scale, unit, device_class)
}
```

Register types: `uint16`, `int16`, `uint32`, `enum16`

## License

See [LICENSE](LICENSE)

## References

- [Home Assistant Sensor Component](https://www.home-assistant.io/integrations/sensor/)
- [pymodbus Library](https://pymodbus.readthedocs.io/)
