# V-SOL Adapter

The V-SOL adapter provides support for V-SOL GPON OLTs (V1600G series).

## Overview

| Property | Value |
|----------|-------|
| Package | `github.com/nanoncore/nano-southbound/vendors/vsol` |
| Tested Models | V1600G1, V1600G1-B |
| Firmware | V2.1.6R |
| Enterprise OID | `1.3.6.1.4.1.37950` |

## Protocol Support

| Protocol | Port | Use |
|----------|------|-----|
| CLI (SSH) | 22 | Configuration, provisioning |
| SNMP v2c | 161 | Monitoring, telemetry |

## Features

- Full DriverV2 implementation
- ONU discovery and provisioning
- Line profile management
- SNMP-based optical monitoring
- VLAN management
- Service port configuration

## Quirks & Special Handling

### Non-Compliant SSH

V-SOL OLTs have a non-standard SSH implementation:

- Only supports password authentication (no keyboard-interactive)
- May require legacy key exchange algorithms
- Password prompt differs from standard SSH

```go
// Handled internally by the CLI driver
if vendor == VendorVSOL {
    sshConfig.Auth = []ssh.AuthMethod{ssh.Password(password)}
    sshConfig.KeyExchanges = append(sshConfig.KeyExchanges,
        "diffie-hellman-group1-sha1")
}
```

### Admin State vs RX Power

The SNMP admin_state OID does not change when an ONU is deactivated via CLI:

| State | Admin State OID | RX Power |
|-------|-----------------|----------|
| Active | 1 (enabled) | -25.3 dBm |
| Suspended | 1 (enabled) | "N/A" |

**Use RX Power to determine actual online status.**

### Phase State OID

The Phase State OID (`.2.1.10`) is not available on V1600G1 firmware V2.1.6R. Use RX Power instead.

### Auto-Learn Line Profiles

V-SOL OLTs may auto-assign line profiles based on ONU model. This can override manual VLAN configuration:

```
Solution: Always use explicit line profile provisioning
```

---

## SNMP OID Reference

### Base OIDs

| Path | Content |
|------|---------|
| `1.3.6.1.4.1.37950.1.1.5.10.*` | System, GE ports, VLANs, PON ports |
| `1.3.6.1.4.1.37950.1.1.6.*` | ONU/ONT data |

### ONU Information Table

**Base:** `1.3.6.1.4.1.37950.1.1.6.1.1.2.1`

| Suffix | Description | Type |
|--------|-------------|------|
| `.1.{p}.{o}` | PON Port Index | INTEGER |
| `.2.{p}.{o}` | ONU ID | INTEGER |
| `.3.{p}.{o}` | ONU Profile | STRING |
| `.4.{p}.{o}` | Auth Type | INTEGER |
| `.5.{p}.{o}` | Serial Number | STRING |
| `.6.{p}.{o}` | Model | STRING |
| `.7.{p}.{o}` | Vendor ID | STRING |
| `.10.{p}.{o}` | Phase State | STRING |

### ONU Line Profile Table

**Base:** `1.3.6.1.4.1.37950.1.1.6.2.2.7.1`

| Suffix | Description | Type |
|--------|-------------|------|
| `.4.{p}.{o}` | Line Profile Name | STRING |

### ONU Optical Table

**Base:** `1.3.6.1.4.1.37950.1.1.6.1.1.3.1`

| Suffix | Description | Type | Example |
|--------|-------------|------|---------|
| `.3.{p}.{o}` | Temperature | STRING | `"47.500(C)"` |
| `.4.{p}.{o}` | Voltage | STRING | `"3.26(V)"` |
| `.5.{p}.{o}` | Bias Current | STRING | `"7.130(mA)"` |
| `.6.{p}.{o}` | TX Power | STRING | `"2.400(dBm)"` |
| `.7.{p}.{o}` | RX Power | STRING | `"-25.850(dBm)"` |
| `.8.{p}.{o}` | Distance | INTEGER | meters |

### VLAN Table

**Base:** `1.3.6.1.4.1.37950.1.1.5.10.2.6.1`

| Suffix | Description | Type | Example |
|--------|-------------|------|---------|
| `.1.{vid}` | VLAN ID | Gauge32 | `702` |
| `.2.{vid}` | VLAN Name | STRING | `"cpe"` |
| `.3.{vid}` | Tagged Ports (hex) | Hex-STRING | `"00008000"` |
| `.4.{vid}` | Untagged Ports (hex) | Hex-STRING | `"FFFF0000"` |

### Service VLAN Table

**Base:** `1.3.6.1.4.1.37950.1.1.6.1.1.8.7.1`

| Suffix | Description | Type |
|--------|-------------|------|
| `.6.{p}.{o}.{g}` | GEM Port Service Name | STRING |
| `.7.{p}.{o}.{g}` | Service VLAN | INTEGER |
| `.8.{p}.{o}.{g}` | User VLAN | INTEGER |

### PON Port Traffic Table

**Base:** `1.3.6.1.4.1.37950.1.1.6.1.2.1`

| Suffix | Description | Type |
|--------|-------------|------|
| `.6.{p}` | Input Rate (bps) | Counter |
| `.7.{p}` | Output Rate (bps) | Counter |
| `.8.{p}` | Input Octets | Counter64 |
| `.9.{p}` | Output Octets | Counter64 |

### ONU Traffic Table

**Base:** `1.3.6.1.4.1.37950.1.1.6.1.1.5.1`

| Suffix | Description | Type |
|--------|-------------|------|
| `.1.{p}.{o}` | Upstream Bytes | Counter64 |
| `.2.{p}.{o}` | Downstream Bytes | Counter64 |

### Index Format

```
PON Index: 1 = 0/1, 2 = 0/2, ..., 8 = 0/8
ONU Index: 1-128 (ONU ID on the PON)
GEM Index: 1-8 (GEM port on the ONU)

Full index: {pon_idx}.{onu_idx} or {pon_idx}.{onu_idx}.{gem_idx}
Example: 1.6 = PON 0/1, ONU 6
Example: 1.6.1 = PON 0/1, ONU 6, GEM 1
```

---

## CLI Command Reference

### Mode Hierarchy

```
User Mode (>)
  └── enable → Privileged Mode (#)
                └── configure terminal → Config Mode (config)#
                                          └── interface gpon X/Y → (config-pon-X/Y)#
```

### ONU Discovery

```
show onu autofind all
show onu autofind gpon 0/1
```

### ONU Provisioning

```
interface gpon 0/1
onu add 6 profile AN5506-04-F1 sn FHTT59CB8310
onu 6 profile line name line_vlan_999
exit
```

Or using auto-confirm (auto-assigns ONU ID):

```
interface gpon 0/1
onu confirm
exit
```

### ONU Management

```
# List ONUs
show onu info all
show onu info gpon 0/1

# ONU state
show onu state gpon 0/1

# Suspend/Resume
interface gpon 0/1
onu 6 deactivate
onu 6 activate
exit

# Delete
interface gpon 0/1
no onu 6
exit
```

### Profile Management

```
# List profiles
show profile onu
show profile line

# Show profile detail
show profile onu name AN5506-04-F1
show profile line name line_vlan_999

# Create line profile
configure terminal
profile line name line_vlan_999
  tcont 1 name tcont_1 dba default
  gemport 1 name gemport_1 tcont 1
  service INTERNET gemport 1 vlan 999 cos 0-7
  service-port 1 gemport 1 user-vlan 999 vlan 999
  commit
exit
```

### VLAN Management

```
# List all VLANs
show vlan all

# Show VLAN detail (returns IP, MAC, IPv6, port assignments)
show vlan 702

# Create VLAN
configure terminal
vlan 999
name customer_999
exit
exit

# Delete VLAN
configure terminal
no vlan 999
exit
```

#### `show vlan {id}` Output Format

```
Vlan ID        : 702
Name           : cpe
IP Address     : 10.0.0.254/24
IPv6 Address   :
    Link-Local : fe80::2be:8207:1bff:fe67:3e6d
Mac Address    : 80:07:1b:67:3e:6d
Tagged Ports   : ge0/11
                 xaui
Untagged Ports :
```

#### Parser Details

The `GetVLAN()` parser handles several V-SOL-specific output quirks:

- **Multi-line ports**: Tagged/Untagged Ports can span multiple lines. Continuation lines are indented and contain only port names (no `:` separator).
- **Nested IPv6**: The `IPv6 Address` field has a sub-field `Link-Local` on the next indented line.
- **Empty fields**: Fields with no value (e.g., empty untagged ports) are stored as empty arrays in metadata.
- **CIDR notation**: IP addresses include the subnet mask (e.g., `10.0.0.254/24`).

All parsed vendor-specific fields are stored in `VLANInfo.Metadata`:

| Field | Metadata Key | Description |
|-------|-------------|-------------|
| IP Address | `ip_address` | IP with CIDR notation |
| Mac Address | `mac_address` | OLT interface MAC |
| IPv6 Link-Local | `ipv6_link_local` | IPv6 link-local address |
| Tagged Ports | `tagged_ports` | String array of port names |
| Untagged Ports | `untagged_ports` | String array of port names |

#### VLAN Enrichment (ListVLANs)

`ListVLANs()` performs per-VLAN enrichment by calling `GetVLAN()` for each VLAN:

1. Sends `show vlan all` to get the list of VLAN IDs
2. For each VLAN, sends `show vlan {id}` to capture detailed fields
3. Merges enriched data (name, type, metadata) into each `VLANInfo` entry
4. The per-VLAN enrichment adds ~1s per VLAN but runs only during periodic config sync

---

## Implementation Details

### Adapter Files

| File | Purpose |
|------|---------|
| `adapter.go` | Main DriverV2 implementation |
| `snmp_oids.go` | SNMP OID constants |
| `cli_commands.go` | CLI command builders |
| `profile_manager.go` | Profile operations |
| `adapter_test.go` | Unit tests |
| `adapter_integration_test.go` | Integration tests |

### SNMP Value Parsing

```go
// Parse optical value string
// Input: "-25.850(dBm)"
// Output: -25.850
func ParseOpticalString(s string) (float64, error) {
    re := regexp.MustCompile(`^(-?\d+\.?\d*)\s*\(.*\)$`)
    matches := re.FindStringSubmatch(s)
    if len(matches) < 2 {
        return 0, fmt.Errorf("invalid format")
    }
    return strconv.ParseFloat(matches[1], 64)
}
```

### Offline Detection

```go
func (a *Adapter) isONUOnline(rxPower string) bool {
    return rxPower != "N/A" && rxPower != ""
}
```

---

## Known Limitations

| Feature | Status | Notes |
|---------|--------|-------|
| Phase State OID | Not available | Use RX Power instead |
| Distance OID | Firmware dependent | May not work on all versions |
| CPU/Memory metrics | Not available | No SNMP OIDs |
| Traffic counters | Available | PON port rate/octets and per-ONU bytes via proprietary SNMP OIDs |
| Alarm commands | Partial | Use `show alarm summary` |

---

## Quick Reference Commands

```bash
# SNMP: ONU Serial Numbers
snmpwalk -v 2c -c public 10.0.0.254 1.3.6.1.4.1.37950.1.1.6.1.1.2.1.5

# SNMP: ONU RX Power
snmpwalk -v 2c -c public 10.0.0.254 1.3.6.1.4.1.37950.1.1.6.1.1.3.1.7

# SNMP: Line Profiles
snmpwalk -v 2c -c public 10.0.0.254 1.3.6.1.4.1.37950.1.1.6.2.2.7.1.4

# SNMP: VLAN Table
snmpwalk -v 2c -c public 10.0.0.254 1.3.6.1.4.1.37950.1.1.5.10.2.6.1

# SNMP: Service VLANs
snmpwalk -v 2c -c public 10.0.0.254 1.3.6.1.4.1.37950.1.1.6.1.1.8.7.1.7

# SNMP: PON Port Input Octets
snmpwalk -v 2c -c public 10.0.0.254 1.3.6.1.4.1.37950.1.1.6.1.2.1.8

# SNMP: PON Port Output Octets
snmpwalk -v 2c -c public 10.0.0.254 1.3.6.1.4.1.37950.1.1.6.1.2.1.9

# SNMP: ONU Upstream Bytes
snmpwalk -v 2c -c public 10.0.0.254 1.3.6.1.4.1.37950.1.1.6.1.1.5.1.1

# SNMP: ONU Downstream Bytes
snmpwalk -v 2c -c public 10.0.0.254 1.3.6.1.4.1.37950.1.1.6.1.1.5.1.2
```

---

## See Also

- [[Protocol-CLI]] - SSH/CLI driver details
- [[Protocol-SNMP]] - SNMP driver details
- [[Vendor-Comparison]] - Compare with other vendors
- [[Troubleshooting]] - Common issues
