# Huawei Adapter

The Huawei adapter provides support for Huawei GPON OLTs (MA5600T, MA5800-X series).

## Overview

| Property | Value |
|----------|-------|
| Package | `github.com/nanoncore/nano-southbound/vendors/huawei` |
| Tested Models | MA5600T, MA5800-X |
| Enterprise OID | `1.3.6.1.4.1.2011` |

## Protocol Support

| Protocol | Port | Use |
|----------|------|-----|
| CLI (SSH) | 22 | Configuration, provisioning |
| SNMP v2c | 161 | Monitoring, telemetry |

## Features

- Full DriverV2 implementation
- Dual-protocol support (CLI + SNMP)
- ONT discovery and provisioning
- Line and service profile management
- SNMP-based monitoring

## CLI Mode Hierarchy

```
<hostname>           # User mode
  └── enable
<hostname>#          # Privileged mode
  └── config
<hostname>(config)#  # Global config
  └── interface gpon 0/1
<hostname>(config-if-gpon-0/1)#  # Interface mode
```

## Key Command Differences from V-SOL

| Operation | Huawei | V-SOL |
|-----------|--------|-------|
| Add ONU | `ont add {id} 0 sn-auth {sn} omci ont-lineprofile-id {lp}` | `onu add {id} profile {p} sn {sn}` |
| Delete ONU | `ont delete {id}` | `no onu {id}` |
| Suspend ONU | `ont deactivate {id}` | `onu {id} deactivate` |
| Resume ONU | `ont activate {id}` | `onu {id} activate` |
| Show ONUs | `display ont info 0 all` | `show onu info all` |
| Show VLANs | `display vlan all` | `show vlan all` |
| Create VLAN | `vlan {id} smart` | `vlan {id}` |
| Delete VLAN | `undo vlan {id}` | `no vlan {id}` |

## Profile Requirements

Huawei requires two profiles for provisioning:

| Profile Type | Purpose | Required |
|--------------|---------|----------|
| Line Profile | Service configuration (VLAN, bandwidth, QoS) | Yes |
| Service Profile | Hardware/port configuration | Yes |

### Provisioning Example

```
interface gpon 0/1
ont add 6 0 sn-auth FHTT59CB8310 omci ont-lineprofile-id 10 ont-srvprofile-id 10
quit
```

## SNMP OID Reference

### ONU Information

**Base:** `1.3.6.1.4.1.2011.6.128.1.1.2.43.1`

| Suffix | Description | Type |
|--------|-------------|------|
| `.1.{frame}.{slot}.{port}.{ont}` | ONT ID | INTEGER |
| `.3.{frame}.{slot}.{port}.{ont}` | Serial Number | STRING |
| `.5.{frame}.{slot}.{port}.{ont}` | Run State | INTEGER |
| `.9.{frame}.{slot}.{port}.{ont}` | Description | STRING |

### ONU Optical

**Base:** `1.3.6.1.4.1.2011.6.128.1.1.2.51.1`

| Suffix | Description | Type |
|--------|-------------|------|
| `.4.{frame}.{slot}.{port}.{ont}` | RX Power | INTEGER (0.01 dBm) |
| `.5.{frame}.{slot}.{port}.{ont}` | TX Power | INTEGER (0.01 dBm) |
| `.6.{frame}.{slot}.{port}.{ont}` | Temperature | INTEGER (0.1 C) |

### Index Format

Huawei uses a four-level index:

```
{frame}.{slot}.{port}.{ont}

Example: 0.1.0.6
- frame = 0
- slot = 1
- port = 0
- ont = 6
```

## CLI Command Reference

### ONT Discovery

```
display ont autofind all
display ont autofind 0/1/0
```

### ONT Management

```
# List ONTs
display ont info 0 all
display ont info 0/1/0 all

# ONT state
display ont info 0/1/0 6

# Suspend/Resume
interface gpon 0/1
ont deactivate 0 6
ont activate 0 6
quit

# Delete
interface gpon 0/1
ont delete 0 6
quit
```

### Profile Management

```
# List profiles
display ont-lineprofile gpon all
display ont-srvprofile gpon all

# Create line profile
ont-lineprofile gpon profile-id 10 profile-name "customer_profile"
  tcont 1 dba-profile-id 1
  gem add 1 eth tcont 1
  gem mapping 1 0 vlan 999
  commit
  quit

# Create service profile
ont-srvprofile gpon profile-id 10 profile-name "customer_service"
  ont-port eth 1
  commit
  quit
```

### VLAN Management

```
# Show VLANs
display vlan all

# Create VLAN
vlan 999 smart
vlan desc 999 description "Customer VLAN"

# Delete VLAN
undo vlan 999
```

## Implementation Details

### Adapter Files

| File | Purpose |
|------|---------|
| `adapter.go` | Main DriverV2 implementation |
| `snmp_oids.go` | SNMP OID constants |
| `helpers.go` | Parsing utilities |
| `adapter_test.go` | Unit tests |

### SNMP Value Parsing

Huawei returns optical values as integers with scaling:

```go
// RX Power: value in 0.01 dBm
func ParseHuaweiPower(value int) float64 {
    return float64(value) / 100.0
}

// Temperature: value in 0.1 degrees
func ParseHuaweiTemp(value int) float64 {
    return float64(value) / 10.0
}
```

## Known Differences from V-SOL

| Feature | Huawei | V-SOL |
|---------|--------|-------|
| Profile binding | During ONT add | Separate command |
| SNMP index | 4-level (frame.slot.port.ont) | 2-level (pon.onu) |
| Optical units | Integer (scaled) | String with units |
| Admin state | Updates on deactivate | Does not update |
| Phase state | Available | Not on all firmware |

## Troubleshooting

### ONT Not Appearing

1. Check auto-find: `display ont autofind all`
2. Verify serial format matches
3. Check fiber connection

### Profile Mismatch

```
Error: Line profile not found
```

- Verify profile exists: `display ont-lineprofile gpon all`
- Check profile ID vs name

### SNMP Index Parsing

Huawei's 4-level index can be confusing:

```go
// Parse "0.1.0.6" to components
func ParseHuaweiIndex(s string) (frame, slot, port, ont int) {
    parts := strings.Split(s, ".")
    frame, _ = strconv.Atoi(parts[0])
    slot, _ = strconv.Atoi(parts[1])
    port, _ = strconv.Atoi(parts[2])
    ont, _ = strconv.Atoi(parts[3])
    return
}
```

## See Also

- [[Vendor-VSOL]] - V-SOL comparison
- [[Vendor-Comparison]] - Full feature matrix
- [[Protocol-CLI]] - CLI driver details
- [[Protocol-SNMP]] - SNMP driver details
