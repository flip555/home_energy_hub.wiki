# Installation Guide

## HACS Installation (Recommended)

1. Open HACS in Home Assistant
2. Go to Integrations
3. Click the three dots in the top right
4. Select "Custom repositories"
5. Add `https://github.com/flip555/home_energy_hub` as a repository URL
6. Select "Integration" as category
7. Click "Add"
8. Find "Home Energy Hub" in the list and install
9. Restart Home Assistant

## Manual Installation

1. Download this repository
2. Copy the `home_energy_hub` folder to your `config/custom_components/` directory
3. Restart Home Assistant

## Docker & Container Installation

When running Home Assistant in Docker or other container environments, additional configuration is required for USB/serial device access.

### Docker Compose Setup

Add the following to your `docker-compose.yml` to pass through USB serial devices:

```yaml
services:
  homeassistant:
    # ... existing configuration ...
    devices:
      # Method 1: Pass specific device by path (may change)
      - /dev/ttyUSB0:/dev/ttyUSB0
      
      # Method 2: Pass by device ID (recommended - persistent)
      - /dev/serial/by-id/usb-FTDI_FT232R_USB_UART_XXXXXXXX-if00-port0:/dev/ttyUSB0
      
      # Method 3: Pass all serial devices (use with caution)
      - /dev/serial:/dev/serial
```

### Finding Your Serial Device

To find the correct device path, run these commands on the host system:

```bash
# List all serial devices
ls -la /dev/ttyUSB* /dev/ttyACM*

# List by ID (persistent across reboots)
ls -la /dev/serial/by-id/

# Get detailed device information
udevadm info -a -n /dev/ttyUSB0
```

### Proxmox LXC Setup

For Proxmox LXC containers, enable device passthrough:

1. **Edit LXC configuration** (`/etc/pve/lxc/XXX.conf`):
   ```bash
   lxc.cgroup2.devices.allow: c 188:* rwm
   lxc.mount.entry: /dev/serial/by-id/usb-FTDI_FT232R_USB_UART_XXXXXXXX-if00-port0 dev/ttyUSB0 none bind,optional,create=file
   ```

2. **Restart the container**:
   ```bash
   pct restart XXX
   ```

### Proxmox VM Setup

For Proxmox VMs with USB passthrough:

1. **Identify the USB device**:
   ```bash
   lsusb
   ls -la /dev/serial/by-id/
   ```

2. **Add USB device to VM** via Proxmox web interface:
   - Go to VM > Hardware > Add > USB Device
   - Select your USB-to-serial adapter
   - Use by-id path for persistence

3. **Alternative: Command line**:
   ```bash
   qm set XXX -usb1 host=XXXX:XXXX
   ```

## Requirements

- Home Assistant 2023.12.0 or later
- Python 3.9 or later
- Required dependencies (automatically installed):
  - **pymodbus**: Modbus protocol implementation for device communication
  - **aiohttp**: Asynchronous HTTP client for API integrations

## Post-Installation

After installation, proceed to the [Configuration Guide](Configuration) to set up your devices.

## Next Steps

- [Configuration Guide](Configuration) - Set up your devices
- [Supported Integrations](Supported-Integrations) - Explore available devices
- [Development Roadmap](Development-Roadmap) - See planned features
- [Support & Donations](Social-Media-Donations) - Support the project

## Troubleshooting Installation

### Integration Not Appearing
- Restart Home Assistant after installation
- Check that the files are in the correct directory: `config/custom_components/home_energy_hub/`
- Verify HACS installation by checking the HACS log

### Permission Issues
- Ensure proper file permissions for the custom_components directory
- Check that Home Assistant has access to the required system resources

### Missing Dependencies
- Required dependencies are automatically installed during setup
- Check the Home Assistant logs for installation issues
- Ensure your Home Assistant instance has internet access for package downloads

## Getting Help

- [Discord Community](https://discord.gg/4eQbPEETBR) - Real-time support
- [Troubleshooting Guide](Troubleshooting) - Common issues and solutions
- [GitHub Issues](https://github.com/flip555/home_energy_hub/issues) - Bug reports