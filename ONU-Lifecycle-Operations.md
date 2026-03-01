# ONU Lifecycle Operations — DriverV2 API

Advanced ONU lifecycle methods added to the `DriverV2` interface for RMA, soft suspension, port migration, ONU swap, and multi-ONU provisioning.

## New DriverV2 Methods

### SubscriberSnapshot & Config Capture/Restore

The foundation for all lifecycle operations. Captures the full provisioning state of an ONU and can recreate it elsewhere.

```go
// SubscriberSnapshot captures full subscriber config state
type SubscriberSnapshot struct {
    Serial            string                 `json:"serial"`
    PONPort           string                 `json:"pon_port"`
    ONUID             int                    `json:"onu_id"`
    VLAN              int                    `json:"vlan"`
    SVLAN             int                    `json:"svlan,omitempty"`
    LineProfile       string                 `json:"line_profile,omitempty"`
    ServiceProfile    string                 `json:"service_profile,omitempty"`
    ONUProfile        string                 `json:"onu_profile,omitempty"`
    BandwidthUpKbps   int                    `json:"bandwidth_up_kbps,omitempty"`
    BandwidthDownKbps int                    `json:"bandwidth_down_kbps,omitempty"`
    ServicePorts      []ServicePortSnapshot  `json:"service_ports,omitempty"`
    Metadata          map[string]string      `json:"metadata,omitempty"`
    CapturedAt        time.Time              `json:"captured_at"`
}

CaptureSubscriberConfig(ctx, subscriberID string) (*SubscriberSnapshot, error)
RestoreSubscriberConfig(ctx, snapshot *SubscriberSnapshot, targetPONPort string, targetONUID int) (*SubscriberResult, error)
```

**V-SOL:** Reads running config via CLI (`show onu info all`, `show running-config onu N`), parses service ports via `ListServicePorts`. Restores by building a synthetic `Subscriber` and calling `CreateSubscriber`.

**Huawei:** Uses `display ont info` CLI + SNMP ONU list for serial discovery. Restores via `CreateSubscriber` with FSP annotations and profile IDs from snapshot metadata.

---

### ReplaceONU (RMA)

```go
ReplaceONU(ctx context.Context, subscriberID string, newSerial string) (*ReplaceResult, error)

type ReplaceResult struct {
    OldSerial          string
    NewSerial          string
    Snapshot           *SubscriberSnapshot
    VerificationStatus string  // "online", "unverified"
    Warnings           []string
}
```

**Create-first strategy:**
1. `CaptureSubscriberConfig(subscriberID)` — snapshot current state
2. Modify snapshot serial to `newSerial`
3. `RestoreSubscriberConfig(snapshot, samePON, sameONUID)` — create new ONU
4. Verify new ONU online via `GetONUPower`
5. `DeleteSubscriber(oldSubscriberID)` — remove old ONU

**Safety:** If step 3 fails, old ONU remains untouched. If step 5 fails, both ONUs exist temporarily (warning in result, not critical).

---

### Soft Suspension

```go
type SuspensionMode string
const (
    SuspensionModeHard         SuspensionMode = "hard"
    SuspensionModeThrottle     SuspensionMode = "throttle"
    SuspensionModeWalledGarden SuspensionMode = "walled-garden"
    SuspensionModeQuarantine   SuspensionMode = "quarantine"
)

type SuspendOptions struct {
    Mode                  SuspensionMode
    WalledGardenVLAN      int
    ThrottleBandwidthKbps int
}

type SuspensionState struct {
    Mode                 SuspensionMode
    OriginalSnapshot     *SubscriberSnapshot
    AppliedBandwidthKbps int
    AppliedVLAN          int
    SuspendedAt          time.Time
}

SoftSuspendSubscriber(ctx, subscriberID string, opts *SuspendOptions) (*SuspensionState, error)
GetSuspensionState(ctx, subscriberID string) (*SuspensionState, error)
```

**V-SOL implementation:**
- **Throttle:** `findOrCreateBandwidthProfiles` + `buildBandwidthCommands` to apply 64kbps profile
- **Walled-garden:** `DeleteServicePort` + `AddServicePort` redirecting to walled-garden VLAN
- **Quarantine:** Both throttle + walled-garden

**Huawei implementation:**
- **Throttle:** `ont traffic-policy {port} {id} profile-id {bw}` — applies restrictive traffic table
- **Walled-garden:** `undo service-port` + new `service-port` with redirect VLAN

**Backward compatibility:** Existing `SuspendSubscriber` / `ResumeSubscriber` are unchanged. `SoftSuspendSubscriber` is a separate method. `ResumeSubscriber` can detect stored suspension state and restore original config.

---

### MoveSubscriber

```go
MoveSubscriber(ctx, subscriberID string, targetPONPort string, targetONUID int) (*MoveResult, error)

type MoveResult struct {
    OldPONPort         string
    NewPONPort         string
    OldONUID           int
    NewONUID           int
    Snapshot           *SubscriberSnapshot
    VerificationStatus string
    Warnings           []string
}
```

Same create-first pattern as ReplaceONU but targets a different PON port instead of a different serial.

---

### CheckONUCompatibility

```go
CheckONUCompatibility(ctx, subscriberID string, newSerial string) (*CompatibilityReport, error)

type CompatibilityReport struct {
    Compatible             bool
    Warnings               []string
    RequiredProfileChanges []string
    CurrentProfile         string
    SuggestedProfile       string
}
```

Pre-flight check for ONU swap operations. Classifies ONUs by serial prefix to determine PON technology and model type.

**V-SOL:** `classifyONUFromSerial` (VSOL→bridge, HG→router), `ponTechFromSerial` (GPON/EPON/XGS-PON)
**Huawei:** `classifyHuaweiSerial` (HWTC→GPON, XGSH→XGS-PON, EPON→EPON)

**Note:** `swap_onu` is NOT a separate DriverV2 method. It's composed at the agent level from `CheckONUCompatibility` + `ReplaceONU`.

---

### Multi-ONU Operations

```go
AddONUToSubscriber(ctx, subscriberID string, binding model.ONUBinding, tier *model.ServiceTier) (*SubscriberResult, error)
RemoveONUFromSubscriber(ctx, subscriberID string, serial string) error
ListSubscriberONUs(ctx, subscriberID string) ([]model.ONUBinding, error)
```

Enables 1:N subscriber-to-ONU relationships.

**ONUBinding model** (from `model/onu_binding.go`):

```go
type ONUBinding struct {
    Serial   string         `json:"serial"`
    PONPort  string         `json:"pon_port"`
    ONUID    int            `json:"onu_id"`
    Role     ONUBindingRole `json:"role"`      // "primary", "secondary", "redundant"
    Status   string         `json:"status"`
    Metadata map[string]string `json:"metadata,omitempty"`
}
```

**Helpers on Subscriber:** `GetPrimaryONU()`, `GetONUBySerial(serial)`, `AddONU(binding)`, `RemoveONU(serial)` — backward compatible with legacy `ONUSerial` field.

---

## Vendor Comparison

| Operation | V-SOL | Huawei |
|-----------|-------|--------|
| CaptureSubscriberConfig | CLI: `show onu info`, `show running-config` | CLI: `display ont info` + SNMP ONU list |
| RestoreSubscriberConfig | `CreateSubscriber` with synthetic model | `CreateSubscriber` with FSP annotations |
| ReplaceONU | Create-first, `GetONUPower` verification | Create-first, `GetONUPower` verification |
| SoftSuspend (throttle) | Bandwidth profile CLI commands | `ont traffic-policy` with restrictive table |
| SoftSuspend (walled-garden) | Service port VLAN redirect | `undo service-port` + new VLAN mapping |
| MoveSubscriber | Create-first across PON ports (0/X) | Create-first across FSP (F/S/P) |
| CheckONUCompatibility | Serial prefix: VSOL, HG, etc. | Serial prefix: HWTC, XGSH, etc. |
| Multi-ONU | CreateSubscriber with parent annotation | CreateSubscriber with parent annotation |
| Subscriber ID format | `onu-0/1-5` (port-onuID) | `ont-0/1/0-5` (frame/slot/port-ontID) |
