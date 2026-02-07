# Troubleshooting

This page covers common issues and solutions when using nano-southbound.

## Connection Issues

### SSH Connection Refused

```
Error: dial tcp 10.0.0.254:22: connection refused
```

| Cause | Solution |
|-------|----------|
| SSH disabled | Enable SSH on device |
| Firewall | Check firewall rules for port 22 |
| Wrong IP | Verify device IP address |
| Wrong port | Use correct SSH port |

### SSH Authentication Failed

```
Error: ssh: unable to authenticate
```

| Cause | Solution |
|-------|----------|
| Wrong credentials | Verify username/password |
| Account locked | Check account status on device |
| Auth method | V-SOL only supports password auth |

### SNMP Timeout

```
Error: request timeout (OID: 1.3.6.1.2.1.1.1.0)
```

| Cause | Solution |
|-------|----------|
| SNMP disabled | Enable SNMP on device |
| Firewall | Check UDP port 161 |
| Wrong community | Verify community string |
| Network latency | Increase timeout |

**Debug with snmpwalk:**
```bash
snmpwalk -v 2c -c public -t 10 10.0.0.254 1.3.6.1.2.1.1.1.0
```

### NETCONF Connection Failed

```
Error: ssh: handshake failed
```

| Cause | Solution |
|-------|----------|
| NETCONF disabled | Enable NETCONF subsystem |
| Wrong port | Use port 830 (default) |
| Capability mismatch | Check supported capabilities |

---

## V-SOL Specific Issues

### Admin State Not Updating

**Problem:** After `SuspendONU`, SNMP admin_state still shows enabled.

**Explanation:** V-SOL does not update the admin_state OID when deactivating via CLI.

**Solution:** Use RX Power to determine actual status:
```go
// Suspended: RX Power = "N/A"
// Active: RX Power = numeric value
func isOnline(rxPower string) bool {
    return rxPower != "N/A" && rxPower != ""
}
```

### Phase State OID Empty

**Problem:** Phase state OID returns empty or doesn't exist.

**Explanation:** Not available on V1600G1 firmware V2.1.6R.

**Solution:** Use RX Power instead of phase state.

### ONU Still Visible After Delete

**Problem:** Deleted ONU still appears in SNMP `GetONUList`.

**Explanation:** Auto-find re-detects physically connected ONUs.

**Solution:** Expected behavior. The ONU will appear in auto-find but won't have service configuration.

### Auto-Learn Override

**Problem:** Manually configured VLAN gets overwritten.

**Explanation:** V-SOL auto-assigns line profiles based on ONU model.

**Solution:** Use explicit line profile provisioning:
```go
params := types.ProvisionParams{
    LineProfile: "line_vlan_999",
    VLAN:        999,
}
```

---

## Huawei Specific Issues

### Profile Not Found

```
Error: Line profile not found
```

**Cause:** Profile doesn't exist on device.

**Solution:** Create profile first:
```
ont-lineprofile gpon profile-id 10 profile-name "my_profile"
```

### Dual Profile Requirement

**Problem:** Provisioning fails without service profile.

**Explanation:** Huawei requires both line and service profiles.

**Solution:** Provide both profile IDs:
```go
params := types.ProvisionParams{
    LineProfileID:    10,
    ServiceProfileID: 10,
}
```

---

## SNMP Issues

### No Such Object

```
Error: no such object
```

| Cause | Solution |
|-------|----------|
| OID not supported | Check vendor documentation |
| Wrong OID | Verify OID path |
| Index format | Check vendor's index format |

### Invalid Value (2147483647)

**Problem:** SNMP returns 2147483647 for optical readings.

**Explanation:** V-SOL uses max int32 as sentinel for invalid readings.

**Solution:**
```go
const SNMPInvalidValue = 2147483647

func isValidReading(value int) bool {
    return value != SNMPInvalidValue
}
```

### Optical Value Parsing

**Problem:** Can't parse optical values.

**Different formats by vendor:**

| Vendor | Format | Example |
|--------|--------|---------|
| V-SOL | String with units | `"-25.850(dBm)"` |
| Huawei | Integer (0.01 dBm) | `2585` |
| ZTE | Integer (0.01 dBm) | `2585` |

**Solution:** Use vendor-specific parsing:
```go
// V-SOL
func parseVSOLPower(s string) float64 {
    re := regexp.MustCompile(`^(-?\d+\.?\d*)\s*\(.*\)$`)
    // ...
}

// Huawei
func parseHuaweiPower(v int) float64 {
    return float64(v) / 100.0
}
```

---

## CLI Issues

### Command Timeout

```
Error: context deadline exceeded
```

| Cause | Solution |
|-------|----------|
| Slow device | Increase timeout |
| Prompt not matched | Check prompt patterns |
| Command hanging | Check command syntax |

### Unexpected Prompt

```
Error: unexpected prompt
```

**Cause:** Device returned unexpected output.

**Solution:** Check:
1. Device mode (user vs privileged vs config)
2. Vendor-specific prompt patterns
3. Error messages in output

### Mode Transition Failed

**Problem:** Can't enter config mode.

**Solution:** Check enable password:
```go
config := types.EquipmentConfig{
    Username:       "admin",
    Password:       "userpass",
    EnablePassword: "enablepass",
}
```

---

## Performance Issues

### Slow ONU List

**Problem:** `GetONUList` takes too long.

**Causes & Solutions:**

| Cause | Solution |
|-------|----------|
| Many ONUs | Use filter by PON port |
| CLI instead of SNMP | Use SNMP for read operations |
| Network latency | Check network path |

```go
// Filter by PON port
filter := &types.ONUFilter{PONPort: "0/1"}
onus, _ := driverV2.GetONUList(ctx, filter)

// Use SNMP for faster reads
snmpDriver, _ := southbound.NewDriver(types.VendorVSOL, types.ProtocolSNMP)
```

### SNMP Walk Too Slow

**Problem:** WalkSNMP takes too long.

**Solution:** Use BulkGet for known OIDs:
```go
// Slow: walks entire table
results, _ := snmp.WalkSNMP(ctx, baseOID)

// Fast: gets specific OIDs
oids := []string{oid1, oid2, oid3}
results, _ := snmp.BulkGetSNMP(ctx, oids)
```

---

## Error Codes

| Code | Meaning | Recovery |
|------|---------|----------|
| `ONU_EXISTS` | ONU already provisioned | Delete first or update |
| `ONU_NOT_FOUND` | ONU doesn't exist | Check PON port and ID |
| `INVALID_SERIAL` | Bad serial format | Verify serial number |
| `PROFILE_NOT_FOUND` | Profile doesn't exist | Create profile first |
| `VLAN_NOT_FOUND` | VLAN doesn't exist | Create VLAN first |
| `CONNECTION_FAILED` | Can't connect | Check network/credentials |
| `TIMEOUT` | Operation timed out | Retry with longer timeout |

---

## Debug Mode

Enable verbose logging:

```go
import "log"

// Set log level
log.SetFlags(log.LstdFlags | log.Lshortfile)

// Or use environment variable
// NANO_SOUTHBOUND_DEBUG=1
```

---

## Getting Help

If issues persist:

1. Check vendor-specific documentation
2. Verify with direct SNMP/CLI access
3. Enable debug logging
4. Open issue at [nanoncore/nano-southbound](https://github.com/nanoncore/nano-southbound/issues)

## See Also

- [[Vendor-VSOL]] - V-SOL specific documentation
- [[Vendor-Huawei]] - Huawei specific documentation
- [[Protocol-CLI]] - CLI driver troubleshooting
- [[Protocol-SNMP]] - SNMP driver troubleshooting
