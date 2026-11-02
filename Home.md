# Home Energy Hub Wiki

Welcome to the Home Energy Hub documentation! This wiki contains comprehensive guides, setup instructions, and troubleshooting information for the Home Energy Hub Home Assistant integration.

## Quick Links

- [Installation Guide](Installation)
- [Configuration Guide](Configuration)
- [Supported Integrations](Supported-Integrations)
- [Upgrade Notes](Upgrade-Notes)
- [Troubleshooting](Troubleshooting)
- [Development](Development)
- [Development Roadmap](Development-Roadmap)
- [Support & Donations](Social-Media-Donations)
- [Related Projects](Related-Projects) - Complementary integrations that work well with Home Energy Hub

## Overview

Home Energy Hub is a modular Home Assistant custom component for integrating energy management devices. It features a flexible architecture that supports multiple device types and connection methods.

### Key Features

- **Modular Architecture**: Clear separation between connectors, integrations, and core components
- **Multiple Connection Methods**: USB Serial, Telnet Serial, HTTP API, Helper Services
- **Comprehensive Monitoring**: 167 sensors for Seplos V2 BMS, 18 sensors for GEO IHD
- **Helper Services**: IOG-Ohme Slots for tracking active charging during cheap electricity rates
- **Clean Device Organization**: Separate devices for operational data and settings
- **Extensible Platform**: Easy to add new device integrations

## Important Notices

### ⚠️ v2.0.0+ Architecture

This major update introduced a modular architecture with:
- Clear separation between connectors, integrations, and core components
- Factory pattern for dynamic connector selection
- Coordinator pattern for data update coordination
- Platform pattern for Home Assistant entity implementation

### ⚠️ Safety Disclaimer

**Use at Your Own Risk**: This integration is for informational and control purposes only. All electrical installations should be performed by a qualified electrician. Ensure all connected devices have proper safety settings configured.

## Getting Started

1. [Install the integration](Installation)
2. [Configure your devices](Configuration)
3. [Explore supported integrations](Supported-Integrations)
4. [Check the development roadmap](Development-Roadmap) for upcoming features

### Support the Project
- [GitHub Sponsors](https://github.com/sponsors/flip555) - Support ongoing development
- [Discord Community](https://discord.gg/4eQbPEETBR) - Get help and discuss features

## License

This project is licensed under the GPL-3.0 License.