# Development Guide

## Architecture Overview

Home Energy Hub v2.0.0+ uses a modular architecture with clear separation of concerns:

### Core Components

- **Connectors**: Handle communication protocols (USB Serial, Telnet Serial, HTTP API)
- **Integrations**: Device-specific implementations (Seplos V2 BMS, GEO IHD)
- **Core**: Shared functionality, configuration flow, and platform coordination

### Design Patterns

- **Factory Pattern**: Dynamic connector selection at setup time
- **Coordinator Pattern**: Data update coordination and caching with scheduled intervals
- **Platform Pattern**: Home Assistant entity platform implementation
- **Modular Pattern**: Easy extension with new device integrations

## Repository Structure

```
home_energy_hub/
├── .github/                    # GitHub workflows and templates
├── assets/                     # Logo and branding assets
├── config/                     # Example configuration files
├── custom_components/          # Home Assistant custom component
│   └── home_energy_hub/        # Main integration code (v2.0.0+)
│       ├── connectors/         # Connection abstraction layer
│       │   ├── usb_serial.py   # USB-RS485 serial connector
│       │   ├── telnet_serial.py # Telnet serial bridge connector
│       │   └── __init__.py     # Connector factory registration
│       ├── integrations/       # Device-specific implementations
│       │   ├── seplos_v2/      # Seplos V2 BMS integration
│       │   └── geo_ihd/        # GEO IHD energy monitor
│       ├── __init__.py         # Core integration setup
│       ├── config_flow.py      # Configuration flow handlers
│       ├── const.py            # Constants and shared definitions
│       ├── sensor.py           # Core sensor platform
│       ├── utils.py            # Shared utility functions
│       └── translations/       # Internationalization files
├── scripts/                    # Development and build scripts
├── home_energy_hub.wiki/       # Documentation wiki pages
├── CONTRIBUTING.md             # Contribution guidelines
├── hacs.json                   # HACS integration metadata
├── LICENSE                     # GPL-3.0 License
├── README.md                   # Project overview
├── requirements.txt            # Python dependencies
└── TODO.md                     # Development roadmap ideas
```

## Development Setup

### Prerequisites

- Python 3.9+
- Home Assistant development environment
- Git

### Local Development

1. Clone the repository:
   ```bash
   git clone https://github.com/flip555/home_energy_hub.git
   cd home_energy_hub
   ```

2. Set up development environment:
   ```bash
   # Install development dependencies
   pip install -r requirements.txt
   
   # Set up pre-commit hooks
   pre-commit install
   ```

3. Link to Home Assistant custom_components:
   ```bash
   # Create symlink in your Home Assistant config directory
   ln -s $(pwd)/custom_components/home_energy_hub ~/.homeassistant/custom_components/
   ```

### Development Tools

- **Ruff**: Linting and code formatting
- **pre-commit**: Git hooks for code quality
- **HACS**: Home Assistant Community Store integration
- **pymodbus**: Modbus protocol implementation for device communication
- **aiohttp**: Asynchronous HTTP client for API integrations

## Adding New Integrations

### 1. Create Integration Structure

Create a new directory in `integrations/`:
```python
integrations/
└── new_device/
    ├── __init__.py      # Device registration
    ├── coordinator.py   # Data update coordination
    ├── sensor.py        # Sensor platform
    └── manifest.json    # Device metadata
```

### 2. Implement Core Components

#### Coordinator
```python
class NewDeviceCoordinator(DataUpdateCoordinator):
    """Coordinator for New Device data."""
    
    def __init__(self, hass, connector, config):
        super().__init__(hass, logger, name="New Device", update_interval=timedelta(seconds=30))
        self.connector = connector
        self.config = config
    
    async def _async_update_data(self):
        """Fetch data from device."""
        return await self.connector.get_data()
```

#### Sensor Platform
```python
class NewDeviceSensor(Entity):
    """Representation of a New Device sensor."""
    
    def __init__(self, coordinator, sensor_info):
        self.coordinator = coordinator
        self.sensor_info = sensor_info
    
    @property
    def state(self):
        """Return the state of the sensor."""
        return self.coordinator.data.get(self.sensor_info["key"])
```

### 3. Register Integration

In `integrations/new_device/__init__.py`:
```python
from homeassistant.config_entries import ConfigEntry
from homeassistant.core import HomeAssistant

from .coordinator import NewDeviceCoordinator
from .sensor import async_setup_sensor_platform

async def async_setup_entry(hass: HomeAssistant, entry: ConfigEntry) -> bool:
    """Set up New Device from a config entry."""
    
    coordinator = NewDeviceCoordinator(hass, entry.data)
    await coordinator.async_config_entry_first_refresh()
    
    await hass.config_entries.async_forward_entry_setups(entry, ["sensor"])
    return True
```

## Adding New Connectors

### 1. Create Connector Class

In `connectors/`:
```python
class NewConnector:
    """New connector implementation."""
    
    def __init__(self, config):
        self.config = config
    
    async def connect(self):
        """Establish connection."""
        pass
    
    async def get_data(self):
        """Retrieve data from device."""
        pass
    
    async def disconnect(self):
        """Close connection."""
        pass
```

### 2. Register Connector Factory

Update `connectors/__init__.py`:
```python
CONNECTOR_TYPES = {
    "usb_serial": USBRS485SerialConnector,
    "telnet_serial": TelnetSerialConnector,
    "new_connector": NewConnector,  # Add new connector
}
```

## Testing

### Unit Tests

Create tests in `tests/` directory:
```python
import pytest
from custom_components.home_energy_hub.integrations.new_device.coordinator import NewDeviceCoordinator

@pytest.mark.asyncio
async def test_coordinator_update():
    """Test coordinator data update."""
    # Test implementation
    pass
```

### Integration Tests

Test with actual Home Assistant:
```python
from homeassistant.core import HomeAssistant

async def test_integration_setup(hass: HomeAssistant):
    """Test integration setup."""
    # Test setup flow
    pass
```

## Code Quality

### Linting and Formatting

```bash
# Run Ruff linter
ruff check .

# Format code with Ruff
ruff format .

# Run pre-commit hooks
pre-commit run --all-files
```

### Code Standards

- Follow Home Assistant development guidelines
- Use type hints for all function signatures
- Write docstrings for public methods and classes
- Follow PEP 8 style guide

## Documentation

### Updating Documentation

- **README.md**: High-level project overview and quick start
- **Wiki Pages**: Comprehensive user and developer documentation
- **Code Comments**: Inline documentation for complex logic
- **Development Roadmap**: Future plans and feature tracking

### Documentation Structure

- [Home](Home) - Main navigation and overview
- [Installation](Installation) - Setup instructions
- [Configuration](Configuration) - Device configuration
- [Supported Integrations](Supported-Integrations) - Device capabilities
- [Troubleshooting](Troubleshooting) - Common issues and solutions
- [Development](Development) - Contributor guide
- [Development Roadmap](Development-Roadmap) - Future plans
- [Support & Donations](Social-Media-Donations) - Community support

### Adding New Wiki Pages

1. Create new `.md` file in `home_energy_hub.wiki/` directory
2. Update navigation in `wiki/Home.md`
3. Add cross-references to related pages
4. Include links to [Development Roadmap](Development-Roadmap) for planned features

## Release Process

### Version Bumping

- Update version in:
  - `custom_components/home_energy_hub/manifest.json`
  - `hacs.json`
  - `pyproject.toml` (if applicable)

### Changelog

- Update `CHANGELOG.md` with release notes
- Document breaking changes and migration steps

### HACS Submission

- Ensure `hacs.json` is properly configured
- Verify all required assets are present
- Test installation via HACS

## Contributing

### Pull Request Process

1. Fork the repository
2. Create a feature branch
3. Make changes with tests
4. Ensure all checks pass
5. Submit pull request

### Code Review

- All PRs require review before merging
- Ensure tests cover new functionality
- Verify documentation is updated

## Getting Help

- **Discord**: Development discussions
- **GitHub Issues**: Bug reports and feature requests
- **Wiki**: Updated documentation

## License

This project is licensed under the GPL-3.0 License. All contributions must comply with this license.