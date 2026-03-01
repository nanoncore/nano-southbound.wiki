# nano-southbound

**nano-southbound** is a pure Go library providing protocol drivers and vendor-specific adapters for communicating with network equipment (OLTs, BNGs, routers) from various vendors.

## Features

- **Multi-Protocol Support**: CLI/SSH, SNMP, NETCONF, gNMI
- **Multi-Vendor**: V-SOL, Huawei, ZTE, Nokia, Cisco, Juniper, and more
- **Pure Go**: No CGO dependencies, cross-platform compatible
- **Unified Interface**: Common `Driver` interface across all vendors and protocols

## Quick Start

```go
import (
    "context"
    southbound "github.com/nanoncore/nano-southbound"
    "github.com/nanoncore/nano-southbound/types"
)

// Create a driver for V-SOL OLT
driver, err := southbound.NewDriver(types.VendorVSOL, types.ProtocolCLI)
if err != nil {
    log.Fatal(err)
}

// Connect to the OLT
config := types.EquipmentConfig{
    Address:  "10.0.0.254",
    Port:     22,
    Username: "admin",
    Password: "password",
}
if err := driver.Connect(context.Background(), config); err != nil {
    log.Fatal(err)
}
defer driver.Disconnect(context.Background())

// Use DriverV2 for OLT-specific operations
if driverV2, ok := driver.(types.DriverV2); ok {
    onus, _ := driverV2.GetONUList(context.Background(), nil)
    for _, onu := range onus {
        fmt.Printf("ONU %s on %s: %s\n", onu.Serial, onu.PONPort, onu.OperState)
    }
}
```

## Supported Vendors

| Vendor | CLI | SNMP | NETCONF | gNMI | Status | Docs |
|--------|-----|------|---------|------|--------|------|
| V-SOL | Yes | Yes | - | - | Full | [Details](Vendor-VSOL) |
| Huawei | Yes | Yes | - | - | Full | [Details](Vendor-Huawei) |
| ZTE | Yes | Yes | - | - | Supported | - |
| Nokia | - | - | Yes | Yes | Supported | - |
| Cisco | - | - | Yes | Yes | Supported | - |
| Juniper | - | - | Yes | Yes | Supported | - |
| Adtran | - | - | Yes | - | Supported | - |
| Calix | Yes | - | Yes | - | Supported | - |
| DZS | Yes | Yes | - | - | Supported | - |
| FiberHome | Yes | Yes | - | - | Supported | - |
| C-Data | Yes | Yes | - | - | Supported | - |
| Ericsson | - | - | Yes | - | Supported | - |

## Documentation

### Core Concepts
- [[Getting Started|Getting-Started]] - Installation and basic usage
- [[Architecture]] - System design and layered architecture
- [[Driver Interface|Driver-Interface]] - Core interfaces and types

### Protocols
- [[CLI Protocol|Protocol-CLI]] - SSH/CLI driver documentation
- [[SNMP Protocol|Protocol-SNMP]] - SNMP driver documentation
- [[NETCONF Protocol|Protocol-NETCONF]] - NETCONF/YANG driver documentation
- [[gNMI Protocol|Protocol-gNMI]] - gNMI streaming telemetry

### Vendors
- [[V-SOL Adapter|Vendor-VSOL]] - V-SOL V1600G series
- [[V-SOL OMCI Wi-Fi|V-SOL-OMCI-Wi-Fi]] - OMCI Wi-Fi manager, command profiles, readback semantics
- [[Huawei Adapter|Vendor-Huawei]] - Huawei MA5600T/MA5800-X
- [[Vendor Comparison|Vendor-Comparison]] - Feature matrix across vendors

### Lifecycle Operations
- [[ONU Lifecycle Operations|ONU-Lifecycle-Operations]] - RMA, soft suspend, move, swap, multi-ONU API reference

### Development
- [[Extending nano-southbound|Extending]] - Adding new vendor adapters
- [[Troubleshooting]] - Common issues and solutions

## Architecture Overview

```
+------------------+
|   Application    |  (nano-agent, custom apps)
+--------+---------+
         |
+--------v---------+
|     Factory      |  NewDriver(vendor, protocol)
+--------+---------+
         |
+--------v---------+
|  Protocol Driver |  CLI, SNMP, NETCONF, gNMI
+--------+---------+
         |
+--------v---------+
|  Vendor Adapter  |  V-SOL, Huawei, Nokia, etc.
+--------+---------+
         |
+--------v---------+
| Network Equipment|  OLT, BNG, Router
+------------------+
```

## Repository

- **GitHub**: [nanoncore/nano-southbound](https://github.com/nanoncore/nano-southbound)
- **Go Package**: `github.com/nanoncore/nano-southbound`
- **License**: Proprietary
