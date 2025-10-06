# Troubleshooting Guide

## Common Issues and Solutions

### Seplos V2 Connection Issues

#### USB Serial Connection Problems

**Symptoms:**
- "Failed to connect" errors
- No data from BMS
- Serial port permission errors

**Solutions:**
- **Verify Serial Port**: Check that the serial port exists and is accessible
  ```bash
  # Linux: List serial ports
  ls -la /dev/ttyUSB*
  ls -la /dev/ttyACM*
  
  # Windows: Check Device Manager for COM ports
  ```
- **Fix Permissions** (Linux):
  ```bash
  sudo usermod -a -G dialout homeassistant
  sudo chmod 666 /dev/ttyUSB0
  ```
- **Check Cable Connection**: Ensure USB-to-RS485 adapter is properly connected
- **Verify Baud Rate**: Must be 19200 for Seplos V2

#### Telnet Serial Connection Problems

**Symptoms:**
- Connection timeout errors
- "Host unreachable" messages
- Intermittent data loss

**Solutions:**
- **Network Connectivity**: Ping the telnet server to verify connectivity
  ```bash
  ping <telnet-server-ip>
  ```
- **Port Access**: Verify telnet server is running and accessible
  ```bash
  telnet <server-ip> <port>
  ```
- **Firewall Rules**: Ensure firewall allows connections to the telnet port
- **Serial Bridge Configuration**: Check ser2net or ESP serial server settings

#### No Data from BMS

**Symptoms:**
- Integration shows as connected but no sensor data
- Entities show as "unknown" or "unavailable"

**Solutions:**
- **Battery Address**: Verify correct battery address (0x00-0x03)
- **Protocol Compatibility**: Ensure BMS uses Seplos V2 protocol
- **Cable Wiring**: Check RS485 wiring (A, B, GND)
- **Power Cycle**: Restart the BMS and Home Assistant

### GEO IHD Connection Issues

**Symptoms:**
- API connection failures
- Authentication errors
- No energy data

**Solutions:**
- **API Endpoint**: Verify correct API URL and endpoint
- **Authentication**: Check API keys or credentials
- **Network Access**: Ensure Home Assistant can reach the IHD device
- **Device Status**: Verify IHD device is online and responding

## Device Not Appearing

**Symptoms:**
- Integration doesn't show in device list
- No entities created after setup

**Solutions:**
- **Restart Home Assistant**: Required after installation
- **Check Logs**: Look for integration errors in Home Assistant logs
- **Configuration Validation**: Verify all required parameters are set
- **Integration Status**: Check if integration is properly loaded

## Performance Issues

### High CPU Usage

**Symptoms:**
- Slow Home Assistant performance
- High system resource usage

**Solutions:**
- **Adjust Poll Interval**: Increase poll interval for less frequent updates
- **Reduce Sensor Count**: Disable unnecessary sensors if supported
- **Check for Errors**: Continuous errors can cause resource spikes

### Data Latency

**Symptoms:**
- Delayed sensor updates
- Stale data

**Solutions:**
- **Network Latency**: Check network connectivity for remote devices
- **Serial Buffer**: Clear serial buffer or restart connection
- **Poll Interval**: Adjust for balance between freshness and performance

## Log Analysis

### Enabling Debug Logging

Add to `configuration.yaml`:
```yaml
logger:
  default: info
  logs:
    custom_components.home_energy_hub: debug
    custom_components.home_energy_hub.integrations.seplos_v2: debug
    custom_components.home_energy_hub.integrations.geo_ihd: debug
```

### Common Error Messages

- **"Permission denied"**: Serial port permissions issue
- **"Device not found"**: Incorrect serial port or device offline
- **"Timeout"**: Network or serial communication timeout
- **"Protocol error"**: Incompatible device or firmware

## Hardware Issues

### Serial Adapter Problems

- Use quality USB-to-RS485 adapters (FTDI chipset recommended)
- Avoid cheap adapters that may have driver issues
- Check adapter compatibility with your system

### Cable Issues

- Use proper RS485 cables (twisted pair recommended)
- Keep cable lengths reasonable (under 1200 meters)
- Ensure proper termination if using long cables

## Getting Help

### Community Support

- **Discord**: Join our [Discord community](https://discord.gg/4eQbPEETBR) for real-time support
- **GitHub Issues**: Report bugs and feature requests
- **Documentation**: Check the [wiki](Home) for updated guides
- **Development Roadmap**: See planned features and updates
- **Support & Donations**: Help support ongoing development

### Providing Debug Information

When seeking help, include:
- Home Assistant version
- Integration version (v2.0.0+)
- Error logs with debug logging enabled
- Device models and firmware versions
- Connection method and configuration
- Any relevant automation or configuration details

## Docker & Container Issues

### Docker USB Serial Problems

**Symptoms:**
- "Device not found" errors in Docker containers
- Serial port permissions denied
- Device path changes after container restart

**Solutions:**
- **Use Device IDs**: Instead of `/dev/ttyUSB0`, use `/dev/serial/by-id/` paths
  ```bash
  # Find persistent device IDs
  ls -la /dev/serial/by-id/
  ```
- **Docker Compose Configuration**:
  ```yaml
  devices:
    - /dev/serial/by-id/usb-FTDI_FT232R_USB_UART_XXXXXXXX-if00-port0:/dev/ttyUSB0
  ```
- **Check Container Permissions**:
  ```bash
  # Check if device is accessible in container
  docker exec -it homeassistant ls -la /dev/ttyUSB*
  ```

### Proxmox LXC Issues

**Symptoms:**
- USB devices not visible in LXC container
- Permission errors for serial devices
- Device mapping fails after host reboot

**Solutions:**
- **LXC Configuration** (`/etc/pve/lxc/XXX.conf`):
  ```bash
  lxc.cgroup2.devices.allow: c 188:* rwm
  lxc.mount.entry: /dev/serial/by-id/usb-FTDI_FT232R_USB_UART_XXXXXXXX-if00-port0 dev/ttyUSB0 none bind,optional,create=file
  ```
- **Verify Device Mapping**:
  ```bash
  # Check device in container
  ls -la /dev/ttyUSB*
  ls -la /dev/serial/by-id/
  ```
- **Restart Container** after configuration changes:
  ```bash
  pct restart XXX
  ```

### Proxmox VM USB Passthrough

**Symptoms:**
- USB device not detected in VM
- Device disappears after VM restart
- Permission issues in guest OS

**Solutions:**
- **Use USB Passthrough by ID** in Proxmox web interface
- **Command Line Alternative**:
  ```bash
  qm set XXX -usb1 host=XXXX:XXXX
  ```
- **Verify in Guest OS**:
  ```bash
  # Check device detection
  dmesg | grep tty
  lsusb
  ```

### Multi-layer Forwarding (Proxmox > Docker > HA)

For complex setups like Proxmox > Docker > Home Assistant:

1. **Proxmox Level**: Pass USB device to VM/LXC
2. **Docker Level**: Pass device to container via docker-compose
3. **Home Assistant**: Configure integration with correct device path

**Example Proxmox LXC + Docker:**
```bash
# Proxmox LXC config
lxc.cgroup2.devices.allow: c 188:* rwm
lxc.mount.entry: /dev/serial/by-id/usb-FTDI_FT232R_USB_UART_XXXXXXXX-if00-port0 dev/ttyUSB0 none bind,optional,create=file

# Docker compose in LXC
devices:
  - /dev/ttyUSB0:/dev/ttyUSB0
```

## Known Limitations

- **Seplos V2**: Maximum 4 battery addresses (0x00-0x03)
- **Telnet Serial**: Requires stable network connection
- **USB Serial**: May require driver installation on some systems
- **GEO IHD**: Dependent on device API availability
- **Architecture**: v2.0.0+ uses modular design with separate connectors and integrations
- **Container Environments**: Require proper USB device passthrough configuration

## Additional Resources

- [Development Roadmap](Development-Roadmap) - Planned features and future improvements
- [Support & Donations](Social-Media-Donations) - Ways to support the project
- [Development Guide](Development) - Technical documentation for contributors
- [Configuration Guide](Configuration) - Device setup and configuration
- [Installation Guide](Installation) - Setup instructions and requirements

---

*Having issues not covered here? Check our [Discord community](https://discord.gg/4eQbPEETBR) for real-time support!*