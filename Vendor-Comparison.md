# Vendor Comparison

This page compares nano-southbound support across different OLT vendors.

## Protocol Support Matrix

| Vendor | CLI | SNMP | NETCONF | gNMI | Primary |
|--------|-----|------|---------|------|---------|
| V-SOL | Yes | Yes | - | - | CLI |
| Huawei | Yes | Yes | - | - | CLI |
| ZTE | Yes | Yes | - | - | CLI |
| Nokia | - | - | Yes | Yes | NETCONF |
| Cisco | - | - | Yes | Yes | NETCONF |
| Juniper | - | - | Yes | Yes | NETCONF |
| Adtran | - | - | Yes | - | NETCONF |
| Calix | Yes | - | Yes | - | NETCONF |
| DZS | Yes | Yes | - | - | CLI |
| FiberHome | Yes | Yes | - | - | SNMP |
| C-Data | Yes | Yes | - | - | CLI |
| Ericsson | - | - | Yes | - | NETCONF |

## Capability Matrix

| Feature | V-SOL | Huawei | ZTE | Nokia | Cisco |
|---------|-------|--------|-----|-------|-------|
| ONU Discovery | Yes | Yes | Yes | Yes | Yes |
| ONU Provisioning | Yes | Yes | Yes | Yes | Yes |
| ONU Suspend/Resume | Yes | Yes | Yes | Yes | Yes |
| ONU Reboot | Yes | Yes | Yes | Yes | Yes |
| Optical Diagnostics | Yes | Yes | Yes | Yes | Yes |
| VLAN Management | Yes | Yes | Yes | Yes | Yes |
| Service Ports | Yes | Yes | Yes | Yes | Yes |
| Line Profiles | Yes | Yes | Yes | Yes | Yes |
| Bulk Provisioning | Yes | Yes | Yes | Yes | Yes |
| Alarms | Yes | Yes | Yes | Yes | Yes |
| Streaming Telemetry | No | No | No | Yes | Yes |

## Enterprise OIDs

| Vendor | Enterprise OID | ONU Data Path |
|--------|----------------|---------------|
| V-SOL | `1.3.6.1.4.1.37950` | `.1.1.6.1.1.*` |
| Huawei | `1.3.6.1.4.1.2011` | `.6.128.*` |
| ZTE | `1.3.6.1.4.1.3902` | `.1012.*` |
| FiberHome | `1.3.6.1.4.1.5765` | `.1.*` |
| C-Data | `1.3.6.1.4.1.34592` | `.1.3.*` |

## CLI Command Comparison

### ONU Provisioning

| Vendor | Command |
|--------|---------|
| V-SOL | `onu add {id} profile {p} sn {sn}` |
| Huawei | `ont add {id} 0 sn-auth {sn} omci ont-lineprofile-id {lp}` |
| ZTE | `onu {id} type {type} sn {sn}` |
| C-Data | `ont add {id} type {type} sn {sn}` |

### ONU Delete

| Vendor | Command |
|--------|---------|
| V-SOL | `no onu {id}` |
| Huawei | `ont delete {id}` |
| ZTE | `no onu {id}` |
| C-Data | `ont delete {id}` |

### ONU Suspend/Resume

| Vendor | Suspend | Resume |
|--------|---------|--------|
| V-SOL | `onu {id} deactivate` | `onu {id} activate` |
| Huawei | `ont deactivate {id}` | `ont activate {id}` |
| ZTE | `onu {id} deactivate` | `onu {id} activate` |
| C-Data | `ont deactivate {id}` | `ont activate {id}` |

### VLAN Commands

| Vendor | Create | Delete | Show |
|--------|--------|--------|------|
| V-SOL | `vlan {id}` | `no vlan {id}` | `show vlan all` |
| Huawei | `vlan {id} smart` | `undo vlan {id}` | `display vlan all` |
| ZTE | `vlan {id}` | `no vlan {id}` | `show vlan` |

## Profile Requirements

| Vendor | Line Profile | Service Profile | ONU Profile |
|--------|--------------|-----------------|-------------|
| V-SOL | Required | Optional | Required |
| Huawei | Required | Required | - |
| ZTE | Required | Optional | Required |
| Nokia | Required | Required | - |
| Cisco | Required | Required | - |

## SNMP Index Formats

| Vendor | Index Format | Example |
|--------|--------------|---------|
| V-SOL | `{pon}.{onu}` | `1.6` (PON 0/1, ONU 6) |
| Huawei | `{frame}.{slot}.{port}.{onu}` | `0.1.0.6` |
| ZTE | `{slot}.{port}.{onu}` | `1.0.6` |
| FiberHome | `{pon}.{onu}` | `1.6` |

## Optical Value Formats

| Vendor | Format | Example |
|--------|--------|---------|
| V-SOL | String with units | `"-25.850(dBm)"` |
| Huawei | Integer (0.01 dBm) | `2585` = -25.85 dBm |
| ZTE | Integer (0.01 dBm) | `2585` = -25.85 dBm |
| FiberHome | String | `"-25.85"` |

## Known Vendor Quirks

### V-SOL

| Issue | Description | Workaround |
|-------|-------------|------------|
| SSH Auth | Only password auth | Use password method |
| Admin State | Doesn't update on deactivate | Check RX Power |
| Phase State | Not on all firmware | Check RX Power |
| Auto-Learn | May override VLAN | Use explicit line profile |

### Huawei

| Issue | Description | Workaround |
|-------|-------------|------------|
| Dual Profile | Requires both line and service profile | Create both before provision |
| F-Port | May need F-Port config | Check service type |
| Index Format | 4-level index | Parse carefully |

### ZTE

| Issue | Description | Workaround |
|-------|-------------|------------|
| ONU Types | Must specify ONU type | Match to profile |
| GPON Naming | Uses `gpon_olt-X/Y/Z` | Include full path |

### C-Data

| Issue | Description | Workaround |
|-------|-------------|------------|
| Config Lock | Needs `configure lock` | Lock before config |
| GPON Naming | Uses `gpon-olt_X/Y/Z` | Note underscore position |
| Verification | Requires post-write verify | Always verify |

## Documentation Status

| Vendor | Status | Notes |
|--------|--------|-------|
| V-SOL | Complete | Full SNMP/CLI reference |
| Huawei | Partial | Basic commands documented |
| ZTE | Planned | Driver complete |
| Nokia | Planned | NETCONF-based |
| Cisco | Planned | NETCONF-based |
| Others | Planned | Drivers implemented |

## See Also

- [[Vendor-VSOL]] - V-SOL detailed documentation
- [[Vendor-Huawei]] - Huawei detailed documentation
- [[Architecture]] - System design
- [[Extending]] - Adding new vendors
