# Upgrade Notes

## Breaking changes in v2.1+

- **IOG-Ohme Slots removed.** The helper integration is no longer part of Home Energy Hub.
- **Parallel packs removed.** Parallel Seplos V2 support was never functional and has been removed; the integration is single-pack only.
- **Architecture cleanup.** Configuration options were simplified and dead code removed.
- **Required:** delete existing Seplos V2 entries before upgrading. Entity unique IDs changed; delete the old entries, restart Home Assistant, then re-add the integration.

## What's new in v2.2

- **Seplos BMS V3 support** (🧪 experimental) — Modbus RTU over USB-RS485 or Telnet.
  - Pack Info A: voltage, current, capacity, SOC, SOH, cycle count, temperatures.
  - Pack Info B: 16 cell voltages, 4 cell temperatures, environment and power temperatures.
  - 22 sensors per entry.
- **Telnet Serial** is available for both V2 and V3 (✅ tested on V2, 🧪 untested on V3).

## v2.0.0+ architecture

The v2 release introduced a modular architecture with clear separation between connectors, integrations and core components:

- Connector factory for USB serial, Telnet serial and HTTP.
- Coordinator per integration for polling and data updates.
- Platform pattern for Home Assistant entities.
- Separate devices for operational data and settings.

This is what allows new device integrations to be added without changing the transport layer.

## Upgrading checklist

1. Read the breaking changes above.
2. Delete old Seplos V2 entries if you are coming from v2.0.0-alpha.
3. Update through HACS or replace `custom_components/home_energy_hub`.
4. Restart Home Assistant.
5. Re-add the integration and confirm entity names.
6. Check the [Troubleshooting](Troubleshooting) page if entities are missing.
