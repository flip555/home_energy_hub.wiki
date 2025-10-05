# Home Energy Hub Wiki

Welcome to the Home Energy Hub documentation! This wiki contains comprehensive guides, setup instructions, and troubleshooting information for the Home Energy Hub Home Assistant integration.

## Quick Links

- [Installation Guide](Installation)
- [Configuration Guide](Configuration)
- [Supported Integrations](Supported-Integrations)
- [Troubleshooting](Troubleshooting)
- [Development](Development)

## Overview

Home Energy Hub is a modular Home Assistant custom component for integrating energy management devices. It features a flexible architecture that supports multiple device types and connection methods.

### Key Features

- **Modular Design**: Easy to extend with new integrations
- **Multiple Connection Methods**: USB Serial, Telnet Serial, HTTP API
- **Comprehensive Monitoring**: 160+ sensors for detailed energy data
- **Clean Device Organization**: Separate devices for operational data and settings
- **Unified Configuration**: Single domain with category-based setup

## Important Notices

### ⚠️ Breaking Changes (v2.0.0+)

This major update includes significant architectural changes. If updating from a previous version:

- Remove existing Home Energy Hub integration entries
- Re-add the integration with fresh configuration
- Reconfigure any automations or dashboards using these entities

### ⚠️ Safety Disclaimer

**Use at Your Own Risk**: This integration is for informational and control purposes only. All electrical installations should be performed by a qualified electrician. Ensure all connected devices have proper safety settings configured.

## Getting Started

1. [Install the integration](Installation)
2. [Configure your devices](Configuration)
3. [Set up automations and dashboards](Automation-Examples)

## License

This project is licensed under the GPL-3.0 License.