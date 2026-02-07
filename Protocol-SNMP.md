# SNMP Protocol

The SNMP driver provides Simple Network Management Protocol access for monitoring and read operations.

## Overview

| Property | Value |
|----------|-------|
| Package | `github.com/nanoncore/nano-southbound/drivers/snmp` |
| Default Port | 161 (UDP) |
| Versions | v1, v2c, v3 |
| Primary Use | Monitoring, telemetry, read operations |

## Features

- SNMP v1, v2c, and v3 support
- Walk operations for table retrieval
- Bulk GET for efficient multi-OID queries
- Automatic type conversion
- Retry logic for unreliable networks

## Usage

### Basic Connection

```go
import (
    southbound "github.com/nanoncore/nano-southbound"
    "github.com/nanoncore/nano-southbound/types"
)

driver, _ := southbound.NewDriver(types.VendorVSOL, types.ProtocolSNMP)

config := types.EquipmentConfig{
    Address:   "10.0.0.254",
    Port:      161,
    Community: "public",
    Timeout:   10 * time.Second,
}

err := driver.Connect(ctx, config)
```

### SNMP v3 Configuration

```go
config := types.EquipmentConfig{
    Address:       "10.0.0.254",
    Port:          161,
    SNMPVersion:   "3",
    Username:      "snmpuser",
    SecurityLevel: "authPriv",
    AuthProtocol:  "SHA",
    AuthPassword:  "authpass123",
    PrivProtocol:  "AES",
    PrivPassword:  "privpass123",
}
```

### Raw SNMP Access

If the driver implements `SNMPExecutor`:

```go
if snmp, ok := driver.(types.SNMPExecutor); ok {
    // Single GET
    value, err := snmp.GetSNMP(ctx, "1.3.6.1.2.1.1.1.0")
    fmt.Printf("sysDescr: %v\n", value)

    // Walk table
    results, err := snmp.WalkSNMP(ctx, "1.3.6.1.4.1.37950.1.1.6.1.1.2.1.5")
    for oid, value := range results {
        fmt.Printf("%s = %v\n", oid, value)
    }

    // Bulk GET
    oids := []string{
        "1.3.6.1.2.1.1.1.0",
        "1.3.6.1.2.1.1.3.0",
        "1.3.6.1.2.1.1.5.0",
    }
    results, err := snmp.BulkGetSNMP(ctx, oids)
}
```

## OID Index Patterns

### V-SOL ONU Table

V-SOL uses a two-level index for ONU data:

```
OID: 1.3.6.1.4.1.37950.1.1.6.1.1.2.1.{attr}.{pon_idx}.{onu_idx}

Where:
  - attr: Attribute ID (3=profile, 5=serial, 6=model, etc.)
  - pon_idx: PON port index (1=0/1, 2=0/2, ...)
  - onu_idx: ONU ID on that PON (1-128)

Example:
  1.3.6.1.4.1.37950.1.1.6.1.1.2.1.5.1.6
  → attr=5 (serial), pon=1 (0/1), onu=6
  → Serial number of ONU 6 on PON 0/1
```

### Index Conversion

```go
// PON Index to Port
func PONIndexToPort(ponIdx int) string {
    return fmt.Sprintf("0/%d", ponIdx)
}

// Port to PON Index
func PortToPONIndex(port string) int {
    parts := strings.Split(port, "/")
    idx, _ := strconv.Atoi(parts[1])
    return idx
}

// Parse ONU index from OID
func ParseONUIndex(oid string) (ponIdx, onuIdx int) {
    // OID ends with .{pon}.{onu}
    parts := strings.Split(oid, ".")
    n := len(parts)
    ponIdx, _ = strconv.Atoi(parts[n-2])
    onuIdx, _ = strconv.Atoi(parts[n-1])
    return
}
```

## Common OID Tables

### V-SOL ONU Information

| OID | Description | Type |
|-----|-------------|------|
| `.1.3.6.1.4.1.37950.1.1.6.1.1.2.1.3.{p}.{o}` | ONU Profile | STRING |
| `.1.3.6.1.4.1.37950.1.1.6.1.1.2.1.5.{p}.{o}` | Serial Number | STRING |
| `.1.3.6.1.4.1.37950.1.1.6.1.1.2.1.6.{p}.{o}` | Model | STRING |
| `.1.3.6.1.4.1.37950.1.1.6.2.2.7.1.4.{p}.{o}` | Line Profile | STRING |

### V-SOL ONU Optical

| OID | Description | Type |
|-----|-------------|------|
| `.1.3.6.1.4.1.37950.1.1.6.1.1.3.1.3.{p}.{o}` | Temperature | STRING |
| `.1.3.6.1.4.1.37950.1.1.6.1.1.3.1.6.{p}.{o}` | TX Power | STRING |
| `.1.3.6.1.4.1.37950.1.1.6.1.1.3.1.7.{p}.{o}` | RX Power | STRING |

### Standard MIB-II

| OID | Description |
|-----|-------------|
| `1.3.6.1.2.1.1.1.0` | sysDescr |
| `1.3.6.1.2.1.1.3.0` | sysUpTime |
| `1.3.6.1.2.1.1.5.0` | sysName |

## Value Parsing

### Optical Values

V-SOL returns optical values as strings with units:

```go
// Examples:
// "-28.530(dBm)"
// "47.500(C)"
// "3.28(V)"

func ParseOpticalValue(s string) (float64, error) {
    // Remove unit suffix
    re := regexp.MustCompile(`^(-?\d+\.?\d*)\s*\(.*\)$`)
    matches := re.FindStringSubmatch(s)
    if len(matches) < 2 {
        return 0, fmt.Errorf("invalid format: %s", s)
    }
    return strconv.ParseFloat(matches[1], 64)
}
```

### Offline ONU Values

When an ONU is offline:

| Metric | Value |
|--------|-------|
| RX Power | `"N/A"` |
| TX Power | `"N/A"` |
| Temperature | `"0.000(C)"` or `"N/A"` |

```go
func IsONUOnline(rxPower string) bool {
    return rxPower != "N/A" && rxPower != ""
}
```

### Invalid Value Sentinel

V-SOL uses `2147483647` (max int32) to indicate invalid readings:

```go
const SNMPInvalidValue = 2147483647

func IsValidReading(value int) bool {
    return value != SNMPInvalidValue
}
```

## Configuration Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `Address` | string | required | OLT IP address |
| `Port` | int | 161 | SNMP port |
| `Community` | string | "public" | SNMP v1/v2c community |
| `SNMPVersion` | string | "2c" | "1", "2c", or "3" |
| `Timeout` | Duration | 10s | Request timeout |
| `Retries` | int | 3 | Retry count |

### SNMP v3 Options

| Option | Type | Values |
|--------|------|--------|
| `SecurityLevel` | string | noAuthNoPriv, authNoPriv, authPriv |
| `AuthProtocol` | string | MD5, SHA, SHA224, SHA256, SHA384, SHA512 |
| `AuthPassword` | string | Authentication password |
| `PrivProtocol` | string | DES, AES, AES192, AES256 |
| `PrivPassword` | string | Privacy password |

## Performance

### Walk vs BulkGet

```go
// Walk: retrieves entire table, many round-trips
results, _ := snmp.WalkSNMP(ctx, "1.3.6.1.4.1.37950.1.1.6.1.1.2.1.5")

// BulkGet: specific OIDs, single round-trip
oids := []string{
    "1.3.6.1.4.1.37950.1.1.6.1.1.2.1.5.1.1",
    "1.3.6.1.4.1.37950.1.1.6.1.1.2.1.5.1.2",
}
results, _ := snmp.BulkGetSNMP(ctx, oids)
```

**Recommendation:** Use Walk for discovery, BulkGet for known OIDs.

## Troubleshooting

### Timeout

```
Error: request timeout
```

**Causes:**
- SNMP not enabled
- Firewall blocking UDP 161
- Wrong community string
- Network latency

### No Such Object

```
Error: no such object
```

**Causes:**
- OID not supported by device
- Wrong OID
- OID requires specific index

### Authentication Error (v3)

```
Error: authentication failure
```

**Causes:**
- Wrong username
- Wrong auth password
- Wrong auth protocol

## See Also

- [[Vendor-VSOL]] - V-SOL SNMP OID reference
- [[Protocol-CLI]] - Alternative for write operations
- [[Driver-Interface]] - SNMPExecutor interface
