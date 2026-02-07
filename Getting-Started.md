# Getting Started

This guide covers installation and basic usage of nano-southbound.

## Prerequisites

- Go 1.24 or later
- Network access to target equipment
- Equipment credentials (SSH, SNMP community, etc.)

## Installation

```bash
go get github.com/nanoncore/nano-southbound
```

## Basic Usage

### Creating a Driver

Use the factory function to create a driver for a specific vendor and protocol:

```go
import (
    "context"
    southbound "github.com/nanoncore/nano-southbound"
    "github.com/nanoncore/nano-southbound/types"
)

// Create a V-SOL CLI driver
driver, err := southbound.NewDriver(types.VendorVSOL, types.ProtocolCLI)
if err != nil {
    log.Fatalf("Failed to create driver: %v", err)
}
```

### Connecting to Equipment

```go
config := types.EquipmentConfig{
    Address:  "10.0.0.254",
    Port:     22,
    Username: "admin",
    Password: "mypassword",
}

ctx := context.Background()
if err := driver.Connect(ctx, config); err != nil {
    log.Fatalf("Failed to connect: %v", err)
}
defer driver.Disconnect(ctx)

// Verify connection
if driver.IsConnected() {
    fmt.Println("Connected successfully")
}
```

### Using DriverV2 for OLT Operations

The `DriverV2` interface provides OLT-specific operations:

```go
// Type assert to DriverV2
driverV2, ok := driver.(types.DriverV2)
if !ok {
    log.Fatal("Driver does not support DriverV2 interface")
}

// List all ONUs
onus, err := driverV2.GetONUList(ctx, nil)
if err != nil {
    log.Fatalf("Failed to get ONU list: %v", err)
}

for _, onu := range onus {
    fmt.Printf("ONU %d on %s: Serial=%s, Status=%s\n",
        onu.ONUID, onu.PONPort, onu.Serial, onu.OperState)
}
```

### Discovering Unprovisioned ONUs

```go
discoveries, err := driverV2.DiscoverONUs(ctx)
if err != nil {
    log.Fatalf("Failed to discover ONUs: %v", err)
}

for _, d := range discoveries {
    fmt.Printf("Found ONU: %s on %s (Model: %s)\n",
        d.Serial, d.PONPort, d.Model)
}
```

### Provisioning an ONU

```go
params := types.ProvisionParams{
    PONPort:     "0/1",
    ONUID:       0,  // Auto-assign
    Serial:      "FHTT59CB8310",
    ONUProfile:  "AN5506-04-F1",
    LineProfile: "line_vlan_999",
    VLAN:        999,
}

result, err := driverV2.ProvisionONU(ctx, params)
if err != nil {
    log.Fatalf("Failed to provision ONU: %v", err)
}

fmt.Printf("Provisioned ONU ID: %d\n", result.ONUID)
```

### SNMP Monitoring

For read-only operations, SNMP is faster:

```go
// Create SNMP driver
snmpDriver, _ := southbound.NewDriver(types.VendorVSOL, types.ProtocolSNMP)

snmpConfig := types.EquipmentConfig{
    Address:   "10.0.0.254",
    Port:      161,
    Community: "public",
}

snmpDriver.Connect(ctx, snmpConfig)
defer snmpDriver.Disconnect(ctx)

// Get ONU optical power
if dv2, ok := snmpDriver.(types.DriverV2); ok {
    power, _ := dv2.GetONUPower(ctx, "0/1", 2)
    fmt.Printf("ONU RX Power: %.2f dBm\n", power.RxPower)
}
```

## Protocol Selection Guide

| Operation | Recommended Protocol | Reason |
|-----------|---------------------|--------|
| List ONUs | SNMP | Faster, lower overhead |
| ONU optical metrics | SNMP | Real-time data |
| Provision ONU | CLI | Write operations require CLI |
| Delete ONU | CLI | Configuration changes |
| OLT status | SNMP | System metrics via SNMP |
| VLAN management | CLI | Configuration changes |

## Error Handling

nano-southbound provides structured error types:

```go
result, err := driverV2.ProvisionONU(ctx, params)
if err != nil {
    // Check for human-readable error
    if humanErr, ok := err.(*types.HumanError); ok {
        fmt.Printf("Device error: %s\n", humanErr.Message)
        fmt.Printf("Recoverable: %v\n", humanErr.Recoverable)
    }

    // Check for specific error codes
    if errors.Is(err, types.ErrONUExists) {
        fmt.Println("ONU already provisioned")
    }
}
```

## Next Steps

- [[Architecture]] - Understand the system design
- [[Driver Interface|Driver-Interface]] - Complete interface reference
- [[Vendor-VSOL]] - V-SOL specific documentation
- [[Troubleshooting]] - Common issues
