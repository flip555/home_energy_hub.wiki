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

#### USB-RS485 Serial
- **Serial Port**: Device path (e.g., `/dev/ttyUSB0`, `COM3`)
- **Baud Rate**: 19200 (Seplos V2 standard)
- **Use Case**: Direct connection via USB-to-RS485 adapter

#### Telnet Serial  
- **Host**: IP address or hostname of your serial-to-telnet bridge
- **Port**: Default 23, or custom port if configured
- **Use Case**: Network-connected setups using ser2net, ESP8266/ESP32 serial servers

### Seplos-Specific Settings

- **Battery Address**: 0x00 to 0x03 (default: 0x00)
- **Pack Mode**: Single or Parallel battery configuration
- **Name Prefix**: Custom prefix for entity names (optional)
- **Poll Interval**: Data refresh rate in seconds (default: 30)

## GEO IHD Configuration

### API Setup

- **API Endpoint**: URL of your GEO IHD API
- **Authentication**: API keys or credentials as required
- **Poll Interval**: Data refresh rate for energy monitoring

## Device Categories

### Battery Systems
- **Seplos V2 BMS**: Advanced battery management with 160+ sensors

### Energy Monitors
- **GEO IHD**: Real-time energy consumption monitoring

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