# Development Roadmap

This roadmap outlines the current development priorities and future plans for the Home Energy Hub integration. The project follows a modular architecture that makes it easy to extend with new device integrations.

## 🎯 Current Focus (v2.x)

### Core Architecture Improvements
- **Global Variable Structure**: Rethink layout using `hass[DOMAIN][ENTRY_ID][SERVICE/DEVICE][ENTRY]` format
- **Coordinator Timing**: Implement scheduled updates at specific intervals (e.g., 30 minutes for tariffs, midnight for daily resets)
- **Code Structure Review**: Break existing modules into functions for better maintainability
- **Enhanced Debug Logging**: Per-module enable/disable functionality with robust error handling

### Seplos V2 BMS Enhancements
- **Multiple Battery Address Support**: Handle multiple battery packs (0x00-0x03)
- **Connection Optimization**: Maintain COM port state globally to reduce overhead
- **Data Retrieval Optimization**: Separate frequent telemetry updates from less critical settings
  - Frequent updates (every 5s): Telemetry and Teledata
  - Less frequent updates (every 60s): Settings and configuration data

## 🚀 Planned Features

### Seplos V3 BMS Integration
- **Reintegrate V3 Code**: Bring back Seplos V3 BMS connector functionality
- **Temperature Sensor Handling**: Ensure accurate PIC extraction for temperature data
- **Battery Address Extraction**: Improve battery pack identification from responses
- **Multiple Address Support**: Move away from fixed strings to dynamic addressing
- **Comprehensive Testing**: Validate functionality across different V3 BMS units

### Energy Provider Integrations
*Note: These are planned future integrations*

#### Octopus Energy
- **Tariff Management**: Support for Agile, Tracker, and other Octopus tariffs
- **Data Persistence**: Ensure tariff entries update even with temporary API outages
- **Sensor Organization**: Restructure sensors with JSON data as attributes on current_price
- **Enhanced Timing**: Improve data update schedules for different tariff types

#### Agile Tariff Features
- **Day-Ahead Forecast**: Import Home Energy Hub day-ahead pricing data
- **Smart Scheduling**: Automated energy usage based on price forecasts

#### Tracker Tariff Enhancements
- **Data Update Optimization**: Improve timing for tracker price updates
- **Historical Analysis**: Track and analyze historical pricing trends

#### Account Information Expansion
- **GraphQL Integration**: Use recently added GraphQL functions for expanded account data
- **Usage Analytics**: Detailed consumption and cost analysis

## 🔄 Configuration Flow Improvements

- **Validation Checks**: Implement comprehensive input validation
- **Multiple Entry Handling**: Support for multiple "helper services" under single entries
- **Service Organization**: Distinct services under unified configuration entries

## 🛠️ Technical Debt & Refactoring

### Code Quality
- **Function Decomposition**: Break large modules into smaller, focused functions
- **Type Hints**: Comprehensive type annotations throughout the codebase
- **Documentation**: Improved inline documentation and API references
- **Testing Coverage**: Expand unit and integration test coverage

### Performance Optimization
- **Memory Management**: Optimize data structures and reduce memory footprint
- **Update Scheduling**: Intelligent scheduling to minimize system impact
- **Connection Pooling**: Efficient management of serial and network connections

## 🌟 Future Vision

### Platform Expansion
The modular architecture enables easy addition of new device categories:

#### Potential Future Integrations
- **Solar Inverters**: Support for popular solar inverter brands
- **EV Chargers**: Integration with electric vehicle charging stations
- **Smart Meters**: Direct smart meter integrations
- **Heat Pumps**: Monitoring and control for heat pump systems
- **Energy Storage**: Additional battery system manufacturers

#### Enhanced Analytics
- **Energy Flow Visualization**: Real-time energy flow between components
- **Cost Optimization**: Automated cost-saving recommendations
- **Predictive Analytics**: Machine learning for energy usage patterns
- **Carbon Footprint**: Environmental impact tracking

## 📋 Contribution Opportunities

### High Priority
- Seplos V2 multiple battery address support
- Coordinator timing improvements
- Configuration flow validation

### Medium Priority
- Seplos V3 integration
- Octopus Energy tariff support
- Enhanced debug logging

### Low Priority
- Additional device integrations
- Advanced analytics features
- UI/UX improvements

## 🔗 Related Resources

- [Development Guide](Development) - Technical documentation for contributors
- [GitHub Issues](https://github.com/flip555/home_energy_hub/issues) - Current bug reports and feature requests
- [Discord Community](https://discord.gg/4eQbPEETBR) - Development discussions
- [Support & Donations](Social-Media-Donations) - Ways to support the project

## 📝 Version History

### v2.0.0 - Current
- Modular architecture with clear separation of concerns
- Factory pattern for dynamic connector selection
- Coordinator pattern for data update coordination
- Support for Seplos V2 BMS and GEO IHD

---

*This roadmap is a living document and may change based on community feedback and development priorities. Check back regularly for updates!*