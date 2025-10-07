# Configuration Guide

## Overview

Home Energy Hub v2.0.0+ uses a unified configuration flow with category-based organization. All integrations are configured through the same setup process using a modular architecture.

## Adding the Integration

1. Go to **Settings** > **Devices & Services** > **Add Integration**
2. Search for "Home Energy Hub"
3. Select the appropriate category for your device
4. Choose the specific integration
5. Follow the setup wizard

## Seplos V2 BMS Configuration

### Connection Method Selection

Choose between two connection methods:

#### ✅ USB-RS485 Serial (Tested)
- **Serial Port**: Device path (e.g., `/dev/ttyUSB0`, `COM3`)
- **Baud Rate**: 19200 (Seplos V2 standard)
- **Use Case**: Direct connection via USB-to-RS485 adapter
- **Status**: Tested with single Seplos V2 battery pack

#### 🧪 Telnet Serial (Untested)
- **Host**: IP address or hostname of your serial-to-telnet bridge
- **Port**: Default 23, or custom port if configured
- **Use Case**: Network-connected setups using ser2net, ESP8266/ESP32 serial servers
- **Status**: Code implemented but not yet tested - community feedback welcome

### Seplos-Specific Settings

- **Battery Address**: 0x00 to 0x03 (default: 0x00)
- **Pack Mode**: Single or Parallel battery configuration
- **Name Prefix**: Custom prefix for entity names (optional)
- **Poll Interval**: Data refresh rate in seconds (default: 30)

## GEO IHD Configuration

### Account Setup

Before configuring the integration, you need to set up your GEO IHD account and obtain API credentials.

#### Getting Started with GEO IHD API

1. **Create GEO Account**:
   - Visit the [GEO Together Developer Portal](https://support.geotogether.com/en/support/solutions/folders/7000042369)
   - Follow the official setup guide to create your developer account
   - Register your application to obtain API credentials

2. **Required Credentials**:
   - **Email**: Your GEO account email address
   - **Password**: Your GEO account password

3. **API Access**:
   - The integration uses GEO's official API endpoints
   - No additional API keys required beyond your account credentials
   - Data is retrieved using secure authentication

### Integration Setup

- **API Endpoint**: Automatically configured (uses official GEO API)
- **Authentication**: Your GEO account email and password
- **System ID**: Your specific GEO system identifier
- **Poll Interval**: Data refresh rate for energy monitoring (default: 30 seconds)

### Troubleshooting Account Setup

If you encounter issues with GEO IHD setup:

- **Verify Account**: Ensure your GEO account is active and working
- **Check System ID**: Confirm your system ID is correct
- **Network Access**: Ensure Home Assistant can reach GEO API endpoints
- **Official Support**: For account issues, contact [GEO Together Support](https://support.geotogether.com/en/support/solutions/folders/7000042369)

## IOG-Ohme Slots Configuration

### Overview

Track IOG "active charging" when using Ohme chargers, useful for knowing when your Ohme charger has activated Octopus's cheaper household rate. Works with Ohme Integration or any sensor with power W/kW unit of measure (Smart plug, shelly, R4850g2, etc).

### Configuration Settings

- **Name Prefix**: Prefix for all created entities (e.g., 'IOG' creates 'IOG Active Charging Duration Slot 00')
- **Enable Charge Mode Check**: When enabled, checks if charge mode matches the specified value. Requires Ohme Integration. Disable if you only want to track power.
- **Charge Mode Entity**: Select entity that controls charge mode (e.g., select.ohme_home_pro_charge_mode)
- **Charge Mode Value**: Value that indicates smart charging mode (e.g., 'smart_charge', 'Smart Charge')
- **Power Entity**: Power sensor that measures charging power (must use W or kW units)
- **Power Threshold**: Minimum power in watts to consider charging active (e.g., 1700W)
- **Activation Threshold**: Minutes of charging required to activate the cheap slot (e.g., 5 minutes)
- **Update Interval**: How often to update sensor states (10-30 seconds recommended)

### How It Works

The integration tracks charging activity during two time slots:
- **Slot 00**: 00-29 minutes of each hour
- **Slot 30**: 30-59 minutes of each hour

It monitors both power consumption and charge mode to determine when charging is active during these slots, helping you track when your charger activates cheaper electricity rates.

## Device Categories

### Battery Systems
- **Seplos V2 BMS**: Advanced battery management with 167 sensors (80 BMS + 87 Settings)

### Energy Monitors
- **GEO IHD**: Real-time energy consumption monitoring with 18 sensors (9 Electricity + 9 Gas)

### Helper Services
- **IOG-Ohme Slots**: Track active charging during cheap electricity slots

*Check the [Development Roadmap](Development-Roadmap) for planned future integrations*

## Configuration Tips

### Serial Port Permissions
On Linux systems, ensure proper permissions for serial devices:
```bash
sudo usermod -a -G dialout homeassistant
```

### Network Connectivity
For Telnet connections:
- Ensure network connectivity to the serial bridge
- Verify firewall rules allow connections
- Check that the serial bridge is properly configured

### Multiple Devices
You can add multiple instances of the same integration type with different configurations.

## Next Steps

After configuration, proceed to:
- [Supported Integrations](Supported-Integrations) for detailed device information
- [Troubleshooting](Troubleshooting) if you encounter issues
- [Development Roadmap](Development-Roadmap) for upcoming features
- [Support & Donations](Social-Media-Donations) to support the project

## Getting Help

- [Discord Community](https://discord.gg/4eQbPEETBR) for real-time support
- [GitHub Issues](https://github.com/flip555/home_energy_hub/issues) for bug reports
- [Development Guide](Development) for contributing to the project