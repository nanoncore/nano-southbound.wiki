# Driver Interface

This page documents the core interfaces and types in nano-southbound.

## Core Interfaces

### Driver (Base Interface)

The base `Driver` interface is implemented by all vendor adapters:

```go
type Driver interface {
    // Connection management
    Connect(ctx context.Context, config EquipmentConfig) error
    Disconnect(ctx context.Context) error
    IsConnected() bool

    // Subscriber lifecycle (BNG-style operations)
    CreateSubscriber(ctx context.Context, subscriber model.Subscriber) (SubscriberResult, error)
    UpdateSubscriber(ctx context.Context, subscriber model.Subscriber) (SubscriberResult, error)
    DeleteSubscriber(ctx context.Context, name string) error
    SuspendSubscriber(ctx context.Context, name string) error
    ResumeSubscriber(ctx context.Context, name string) error

    // Subscriber queries
    GetSubscriberStatus(ctx context.Context, name string) (SubscriberStatus, error)
    GetSubscriberStats(ctx context.Context, name string) (SubscriberStats, error)

    // Health
    HealthCheck(ctx context.Context) error
}
```

### DriverV2 (OLT Operations)

Extended interface for OLT-specific operations:

```go
type DriverV2 interface {
    Driver  // Embeds base Driver

    // ONU Discovery
    DiscoverONUs(ctx context.Context) ([]ONUDiscovery, error)
    GetONUList(ctx context.Context, filter *ONUFilter) ([]ONUInfo, error)
    GetONUBySerial(ctx context.Context, serial string) (*ONUInfo, error)

    // ONU Management
    ProvisionONU(ctx context.Context, params ProvisionParams) (*ProvisionResult, error)
    UpdateONU(ctx context.Context, ponPort string, onuID int, params UpdateParams) error
    DeleteONU(ctx context.Context, ponPort string, onuID int, force bool) error
    SuspendONU(ctx context.Context, ponPort string, onuID int) error
    ResumeONU(ctx context.Context, ponPort string, onuID int) error
    RestartONU(ctx context.Context, ponPort string, onuID int) error

    // Optical Diagnostics
    GetPONPower(ctx context.Context, ponPort string) (*PONPowerReading, error)
    GetONUPower(ctx context.Context, ponPort string, onuID int) (*ONUPowerReading, error)
    GetONUDistance(ctx context.Context, ponPort string, onuID int) (int, error)
    RunDiagnostics(ctx context.Context, ponPort string, onuID int) (*ONUDiagnostics, error)

    // Port Management
    ListPorts(ctx context.Context) ([]PortInfo, error)
    SetPortState(ctx context.Context, port string, enabled bool) error

    // VLAN Management
    ListVLANs(ctx context.Context) ([]VLANInfo, error)
    GetVLAN(ctx context.Context, vlanID int) (*VLANInfo, error)
    CreateVLAN(ctx context.Context, vlan VLANInfo) error
    DeleteVLAN(ctx context.Context, vlanID int, force bool) error

    // Service Ports
    ListServicePorts(ctx context.Context) ([]ServicePort, error)
    AddServicePort(ctx context.Context, servicePort ServicePort) error
    DeleteServicePort(ctx context.Context, ponPort string, onuID int) error

    // Profiles
    ApplyProfile(ctx context.Context, ponPort string, onuID int, profile ONUProfile) error
    BulkProvision(ctx context.Context, params []ProvisionParams) ([]ProvisionResult, error)

    // Status & Alarms
    GetAlarms(ctx context.Context) ([]OLTAlarm, error)
    GetOLTStatus(ctx context.Context) (*OLTStatus, error)
}
```

### Optional Executor Interfaces

```go
// CLIExecutor for raw CLI access
type CLIExecutor interface {
    ExecCommand(ctx context.Context, command string) (string, error)
    ExecCommands(ctx context.Context, commands []string) ([]string, error)
}

// SNMPExecutor for raw SNMP access
type SNMPExecutor interface {
    GetSNMP(ctx context.Context, oid string) (interface{}, error)
    WalkSNMP(ctx context.Context, oid string) (map[string]interface{}, error)
    BulkGetSNMP(ctx context.Context, oids []string) (map[string]interface{}, error)
}
```

---

## Enums

### Vendor

```go
type Vendor string

const (
    VendorNokia     Vendor = "nokia"
    VendorHuawei    Vendor = "huawei"
    VendorZTE       Vendor = "zte"
    VendorCisco     Vendor = "cisco"
    VendorJuniper   Vendor = "juniper"
    VendorAdtran    Vendor = "adtran"
    VendorCalix     Vendor = "calix"
    VendorDZS       Vendor = "dzs"
    VendorFiberHome Vendor = "fiberhome"
    VendorEricsson  Vendor = "ericsson"
    VendorVSOL      Vendor = "vsol"
    VendorCData     Vendor = "cdata"
    VendorMock      Vendor = "mock"
)
```

### Protocol

```go
type Protocol string

const (
    ProtocolNETCONF Protocol = "netconf"
    ProtocolGNMI    Protocol = "gnmi"
    ProtocolCLI     Protocol = "cli"
    ProtocolSNMP    Protocol = "snmp"
    ProtocolREST    Protocol = "rest"
)
```

### EquipmentType

```go
type EquipmentType string

const (
    EquipmentBNG    EquipmentType = "bng"
    EquipmentOLT    EquipmentType = "olt"
    EquipmentONU    EquipmentType = "onu"
    EquipmentRouter EquipmentType = "router"
)
```

---

## Configuration Types

### EquipmentConfig

```go
type EquipmentConfig struct {
    // Connection
    Address   string        // IP address or hostname
    Port      int           // Connection port (22, 161, 830, etc.)
    Timeout   time.Duration // Connection timeout

    // CLI/SSH Authentication
    Username       string
    Password       string
    EnablePassword string   // For privileged mode

    // SNMP Configuration
    Community   string      // SNMP community string
    SNMPVersion string      // "1", "2c", or "3"

    // SNMP v3
    SecurityLevel   string  // noAuthNoPriv, authNoPriv, authPriv
    AuthProtocol    string  // MD5, SHA
    AuthPassword    string
    PrivProtocol    string  // DES, AES
    PrivPassword    string

    // TLS (for gNMI, NETCONF over TLS)
    TLSEnabled     bool
    TLSSkipVerify  bool
    TLSCertFile    string
    TLSKeyFile     string
    TLSCAFile      string

    // Equipment metadata
    EquipmentType EquipmentType
    Vendor        Vendor
}
```

---

## ONU Types

### ONUDiscovery

Represents an unprovisioned ONU found via auto-find:

```go
type ONUDiscovery struct {
    PONPort      string    // PON port (e.g., "0/1")
    Serial       string    // ONU serial number
    Model        string    // ONU model (if available)
    Vendor       string    // ONU vendor (from serial prefix)
    RxPowerDBm   float64   // Received power at OLT
    DistanceM    int       // Distance in meters
    DiscoveredAt time.Time // Discovery timestamp
}
```

### ONUInfo

Represents a provisioned ONU:

```go
type ONUInfo struct {
    // Identity
    PONPort string // PON port (e.g., "0/1")
    ONUID   int    // ONU ID on the PON port
    Serial  string // Serial number
    Model   string // Model name
    Vendor  string // Vendor (detected from serial)

    // State
    IsOnline   bool   // Online status
    AdminState string // enabled/disabled
    OperState  string // online/offline/unknown

    // Optical Metrics
    RxPowerDBm   float64 // ONU receive power
    TxPowerDBm   float64 // ONU transmit power
    Temperature  float64 // Module temperature (Celsius)
    Voltage      float64 // Module voltage (V)
    BiasCurrent  float64 // Laser bias current (mA)
    DistanceM    int     // Distance from OLT (meters)

    // Configuration
    ONUProfile     string // Hardware profile (e.g., "AN5506-04-F1")
    LineProfile    string // Line profile (e.g., "line_vlan_999")
    ServiceProfile string // Service profile
    VLAN           int    // Service VLAN

    // Bandwidth
    BandwidthUp   int // Upstream limit (Mbps)
    BandwidthDown int // Downstream limit (Mbps)

    // Statistics
    UptimeSeconds  int64  // ONU session uptime
    InputRateBps   uint64 // Current input rate
    OutputRateBps  uint64 // Current output rate

    // Firmware
    FirmwareVersion string
    HardwareVersion string

    // Metadata
    Metadata map[string]interface{}
}
```

### ONUFilter

Filter options for `GetONUList`:

```go
type ONUFilter struct {
    PONPort string // Filter by PON port
    Status  string // Filter by status (online/offline)
    Serial  string // Filter by serial prefix
    VLAN    int    // Filter by VLAN
}
```

### ProvisionParams

Parameters for `ProvisionONU`:

```go
type ProvisionParams struct {
    PONPort     string // Target PON port
    ONUID       int    // ONU ID (0 = auto-assign)
    Serial      string // ONU serial number
    ONUProfile  string // Hardware profile
    LineProfile string // Line profile
    VLAN        int    // Service VLAN
    Description string // Optional description

    // Advanced
    BandwidthUp   int    // Upstream limit (Mbps)
    BandwidthDown int    // Downstream limit (Mbps)
    Metadata      map[string]interface{}
}
```

### ProvisionResult

Result from `ProvisionONU`:

```go
type ProvisionResult struct {
    PONPort     string // Provisioned PON port
    ONUID       int    // Assigned ONU ID
    Serial      string // ONU serial
    Success     bool   // Operation success
    Message     string // Status message
    LineProfile string // Applied line profile
    VLAN        int    // Configured VLAN
}
```

---

## Optical Types

### PONPowerReading

PON port optical power:

```go
type PONPowerReading struct {
    PONPort     string  // Port identifier
    TxPowerDBm  float64 // Transmit power
    Temperature float64 // Module temperature
    Timestamp   time.Time
}
```

### ONUPowerReading

Per-ONU optical power:

```go
type ONUPowerReading struct {
    PONPort     string  // PON port
    ONUID       int     // ONU ID
    RxPower     float64 // ONU receive power (dBm)
    TxPower     float64 // ONU transmit power (dBm)
    OLTRxPower  float64 // Power received at OLT from this ONU
    Temperature float64 // ONU module temperature
    Voltage     float64 // ONU module voltage
    BiasCurrent float64 // Laser bias current
    Timestamp   time.Time
}
```

### ONUDiagnostics

Comprehensive ONU diagnostics:

```go
type ONUDiagnostics struct {
    // Identity
    PONPort string
    ONUID   int
    Serial  string

    // Optical
    RxPowerDBm  float64
    TxPowerDBm  float64
    OLTRxPower  float64
    Temperature float64
    Voltage     float64
    BiasCurrent float64
    DistanceM   int

    // Status
    IsOnline   bool
    AdminState string
    OperState  string
    PhaseState string

    // Firmware
    FirmwareVersion string
    HardwareVersion string

    // Uptime
    UptimeSeconds int64

    // Thresholds (for alerting)
    RxPowerLow  bool // Below -27 dBm
    RxPowerHigh bool // Above -8 dBm
    TempHigh    bool // Above 65°C

    Timestamp time.Time
}
```

---

## VLAN Types

### VLANInfo

```go
type VLANInfo struct {
    ID               int                    // VLAN ID (1-4094)
    Name             string                 // VLAN name
    Type             string                 // VLAN type (e.g., "static", "dynamic")
    Description      string                 // Optional description
    ServicePortCount int                    // Number of service ports using this VLAN
    CreatedAt        time.Time              // When the VLAN was created
    Metadata         map[string]interface{} // Vendor-specific data (IP, MAC, ports, etc.)
}
```

The `Metadata` map stores vendor-specific fields that vary by OLT vendor. For V-SOL, this includes:

| Key | Type | Description |
|-----|------|-------------|
| `ip_address` | string | IP address with CIDR (e.g., `10.0.0.254/24`) |
| `mac_address` | string | MAC address of the VLAN interface |
| `ipv6_link_local` | string | IPv6 link-local address |
| `tagged_ports` | []string | List of tagged port names |
| `untagged_ports` | []string | List of untagged port names |

### ServicePort

```go
type ServicePort struct {
    ID          int    // Service port ID
    PONPort     string // PON port
    ONUID       int    // ONU ID
    GEMPort     int    // GEM port ID
    ServiceVLAN int    // Network-side VLAN
    UserVLAN    int    // Customer-side VLAN
    Description string
}
```

---

## Profile Types

### LineProfile

```go
type LineProfile struct {
    Name        string
    Description string
    Tconts      []LineProfileTcont
    Gemports    []LineProfileGemport
    Services    []LineProfileService
    MVLANs      []int
}

type LineProfileTcont struct {
    ID         int
    Name       string
    DBAProfile string
}

type LineProfileGemport struct {
    ID                int
    Name              string
    TcontID           int
    TrafficLimitUp    string
    TrafficLimitDown  string
}

type LineProfileService struct {
    Name      string
    GemportID int
    VLAN      int
    CoS       string
}
```

### ONUProfile

```go
type ONUProfile struct {
    Name            string
    Description     string
    EthPorts        int
    POTSPorts       int
    VEIPPorts       int
    TcontNum        int
    GemportNum      int
    ServiceAbility  string
}
```

---

## Error Types

### HumanError

Structured error with recovery information:

```go
type HumanError struct {
    Code        string // Error code (ONU_EXISTS, ONU_NOT_FOUND, etc.)
    Message     string // Human-readable message
    Details     string // Additional details
    Recoverable bool   // Can the operation be retried?
    Cause       error  // Underlying error
}

// Common error codes
const (
    ErrCodeONUExists      = "ONU_EXISTS"
    ErrCodeONUNotFound    = "ONU_NOT_FOUND"
    ErrCodeInvalidSerial  = "INVALID_SERIAL"
    ErrCodeProfileNotFound = "PROFILE_NOT_FOUND"
    ErrCodeVLANNotFound   = "VLAN_NOT_FOUND"
    ErrCodeConnectionFailed = "CONNECTION_FAILED"
    ErrCodeTimeout        = "TIMEOUT"
)
```

---

## See Also

- [[Architecture]] - System design overview
- [[Protocol-CLI]] - CLI driver details
- [[Protocol-SNMP]] - SNMP driver details
- [[Vendor-VSOL]] - V-SOL implementation
