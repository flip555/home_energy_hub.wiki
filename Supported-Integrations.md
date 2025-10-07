# Supported Integrations

## Battery Systems

### Seplos V2 BMS

The Seplos V2 BMS integration provides comprehensive monitoring for Seplos V2 battery management systems.

#### Features
- **Dual Device Support**: Automatically creates separate BMS and Settings devices
- **Multiple Connection Methods**: USB Serial and Telnet Serial
- **Comprehensive Sensor Coverage**: 167 sensors total (80 BMS + 87 Settings) including:
  - Cell voltages and temperatures
  - Battery capacity and state of charge
  - Current, voltage, and power measurements
  - System alarms and status indicators
  - Configuration settings and limits

#### Device Organization
- **BMS Device**: Operational data (voltages, currents, temperatures, alarms)
- **Settings Device**: Configuration parameters (limits, thresholds, system settings)
- **Clean Entity Names**: Human-readable names without technical suffixes
- **Proper Device Info**: Manufacturer, model, and software version details

#### Connection Methods
- **✅ USB-RS485 Serial**: Direct connection via USB-to-RS485 adapter (tested with single battery pack)
- **🧪 Telnet Serial**: Network-based connection via serial-to-telnet bridges (untested)

## Energy Monitors

### GEO IHD

The GEO IHD integration provides energy monitoring for GEO in-home displays via HTTP API.

#### Features
- **Dual Device Support**: Separate devices for Electricity and Gas monitoring
- **Electricity Monitoring**: Real-time power consumption with 9 sensors
- **Gas Monitoring**: Gas usage tracking with 9 sensors
- **HTTP API**: Network-based communication
- **Real-time Data**: Live energy usage information

## Helper Services

### IOG-Ohme Slots

Track active charging during cheap electricity slots for Ohme chargers or any power sensor.

#### Features
- **Time Slot Tracking**: Monitors charging activity in two 30-minute slots (00-29 and 30-59)
- **Flexible Power Sources**: Works with Ohme Integration or any power sensor (W/kW units)
- **Smart Charge Mode Detection**: Optional charge mode entity checking
- **Activation Threshold**: Configurable minutes required to activate cheap slot
- **Real-time Duration Tracking**: Live tracking of active charging minutes per slot

#### Configuration Options
- **Power Entity**: Any power sensor with W or kW units (Ohme, Smart plug, shelly, R4850g2, etc)
- **Charge Mode Entity**: Optional select entity for smart charge mode detection
- **Power Threshold**: Minimum power to consider charging active (e.g., 1700W)
- **Activation Threshold**: Minutes of charging required to activate cheap slot (e.g., 5 minutes)

#### Use Case
- Track when Ohme charger activates Octopus's cheaper household rate
- Monitor EV charging activity during specific time windows
- Create automations based on active charging duration

## Connector Types

### ✅ USB-RS485 Serial (Tested)
- Direct connection to compatible devices
- Requires physical serial port access
- Baud rate: 19200 (Seplos V2 standard)
- **Tested with**: Single Seplos V2 battery pack

### 🧪 Telnet Serial (Untested)
- Network-based serial connection via telnet
- Compatible with ser2net, ESP8266/ESP32 serial servers
- Ideal for remote or network-connected setups
- Same protocol as USB serial, different transport
- **Status**: Code implemented but not yet tested

### HTTP API
- RESTful API communication
- Suitable for network-connected devices with web interfaces
- Supports authentication and secure connections

### Helper Service (No External Connection)
- Uses existing Home Assistant entities
- No external device communication required
- Monitors and processes local sensor data

## Device Structure

### Seplos V2 Device Organization

#### BMS Device
- **Operational Data**: Voltages, currents, temperatures, alarms
- **Real-time Monitoring**: Live battery status and performance
- **Safety Information**: Alarm states and protection triggers

#### Settings Device
- **Configuration Parameters**: System limits and thresholds
- **User Settings**: Configurable parameters and options
- **System Information**: Firmware versions and device capabilities

### GEO IHD Device Organization
- **Single Device**: Combined operational and configuration data
- **Energy Metrics**: Electricity and gas consumption
- **Real-time Power**: Current power usage measurements

### IOG-Ohme Slots Device Organization
- **Multiple Sensors**: Duration tracking for both time slots
- **Binary Sensor**: Cheap slot activation status
- **Configuration Entities**: Settings for power threshold and activation minutes

## Integration Comparison

| Integration | Connection Methods | Sensors | Devices | Use Case | Status |
|-------------|-------------------|---------|---------|----------|---------|
| Seplos V2 BMS | ✅ USB-RS485 Serial<br>🧪 Telnet Serial | 167 | 2 (BMS + Settings) | Battery monitoring | Single pack tested |
| GEO IHD | ✅ HTTP API | 18 | 2 (Electricity + Gas) | Energy monitoring | Tested |
| IOG-Ohme Slots | ✅ Helper Service | 3+ | 1 (IOG Slots) | Charging tracking | Tested |

## Adding New Integrations

The modular v2.0.0+ architecture makes it easy to add new integrations. See the [Development](Development) guide for information on extending the platform.

## Future Integrations

The following integrations are planned for future releases. Check the [Development Roadmap](Development-Roadmap) for the latest status:

- **Seplos V3 BMS**: Enhanced battery management system support
- **Octopus Energy**: Energy tariff and consumption monitoring
- **Solar Inverters**: Support for popular solar inverter brands
- **EV Chargers**: Electric vehicle charging station integration

*Note: These are planned features and not currently implemented in v2.0.0*

## Compatibility

### Seplos V2 BMS
- Compatible with Seplos V2 BMS firmware versions 2.0+
- Supports single and parallel battery configurations
- Tested with various Seplos V2-compatible BMS units
- Requires USB-RS485 adapter or telnet serial bridge

### GEO IHD
- Compatible with GEO IHD devices supporting HTTP API
- Supports electricity and gas monitoring (device-dependent)
- Requires network connectivity to IHD device
- Uses asynchronous HTTP requests for real-time data

### IOG-Ohme Slots
- Compatible with any power sensor using W or kW units
- Works with Ohme Integration for charge mode detection
- Requires Home Assistant entities for power and optional charge mode
- No external device communication required

## Getting Help

- [Troubleshooting Guide](Troubleshooting) - Common issues and solutions
- [Discord Community](https://discord.gg/4eQbPEETBR) - Real-time support
- [Development Roadmap](Development-Roadmap) - Planned features and updates
- [Support & Donations](Social-Media-Donations) - Ways to support the project