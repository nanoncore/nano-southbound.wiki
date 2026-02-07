# Architecture

nano-southbound uses a layered architecture with a factory pattern to create vendor-specific drivers that implement common interfaces.

## Layer Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                      Application Layer                       │
│                  (nano-agent, custom apps)                   │
└─────────────────────────────┬───────────────────────────────┘
                              │
┌─────────────────────────────▼───────────────────────────────┐
│                       Factory Layer                          │
│              NewDriver(vendor, protocol) → Driver            │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Capability Matrix                       │    │
│  │  Defines which protocols each vendor supports        │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────────────┬───────────────────────────────┘
                              │
┌─────────────────────────────▼───────────────────────────────┐
│                     Protocol Drivers                         │
│                                                              │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│  │   CLI    │ │   SNMP   │ │ NETCONF  │ │   gNMI   │       │
│  │ (SSH)    │ │ (v2c/v3) │ │ (YANG)   │ │ (gRPC)   │       │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘       │
└───────┼────────────┼────────────┼────────────┼──────────────┘
        │            │            │            │
┌───────▼────────────▼────────────▼────────────▼──────────────┐
│                     Vendor Adapters                          │
│                                                              │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐           │
│  │  V-SOL  │ │ Huawei  │ │  Nokia  │ │  Cisco  │ ...       │
│  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘           │
└───────┼────────────┼────────────┼────────────┼──────────────┘
        │            │            │            │
┌───────▼────────────▼────────────▼────────────▼──────────────┐
│                   Network Equipment                          │
│           OLTs, BNGs, Routers, Switches                      │
└─────────────────────────────────────────────────────────────┘
```

## Package Structure

```
nano-southbound/
├── factory.go              # Driver factory and capability matrix
├── types.go                # Re-exports for backwards compatibility
│
├── types/                  # Core interfaces and types
│   ├── driver.go           # Driver and DriverV2 interfaces
│   ├── driver_v2.go        # Extended OLT operations
│   ├── config.go           # EquipmentConfig
│   ├── enums.go            # Vendor, Protocol, EquipmentType
│   ├── errors.go           # Error types and codes
│   ├── line_profile.go     # Profile management types
│   ├── onu_profile.go      # ONU profile types
│   └── vlan.go             # VLAN and service port types
│
├── drivers/                # Protocol implementations
│   ├── cli/                # SSH/CLI driver
│   │   ├── driver.go       # Connection management
│   │   └── expect.go       # Expect-like session handling
│   ├── snmp/               # SNMP driver
│   │   └── driver.go       # GoSNMP wrapper
│   ├── netconf/            # NETCONF driver
│   │   ├── driver.go       # NETCONF protocol
│   │   └── bbf_yang.go     # Broadband Forum YANG
│   ├── gnmi/               # gNMI driver
│   │   └── driver.go       # gRPC streaming
│   └── mock/               # Test driver
│       └── driver.go       # Simulation support
│
├── vendors/                # Vendor-specific adapters
│   ├── common/             # Shared utilities
│   │   ├── snmp.go         # SNMP helpers
│   │   ├── text.go         # String utilities
│   │   └── annotations.go  # Metadata parsing
│   ├── vsol/               # V-SOL adapter
│   │   ├── adapter.go      # Main implementation
│   │   ├── snmp_oids.go    # OID constants
│   │   ├── cli_commands.go # CLI command builders
│   │   └── *_test.go       # Tests
│   ├── huawei/             # Huawei adapter
│   ├── nokia/              # Nokia adapter
│   ├── cisco/              # Cisco adapter
│   └── ...                 # Other vendors
│
└── model/                  # Domain models
    ├── subscriber.go       # Subscriber definition
    └── servicetier.go      # Service tier definition
```

## Factory Pattern

The factory function `NewDriver` creates the appropriate driver based on vendor and protocol:

```go
// factory.go
func NewDriver(vendor types.Vendor, protocol types.Protocol) (types.Driver, error) {
    // Check if vendor supports the protocol
    caps := CapabilityMatrix[vendor]
    if !caps.SupportsProtocol(protocol) {
        return nil, fmt.Errorf("vendor %s does not support protocol %s", vendor, protocol)
    }

    // Create protocol driver
    var protocolDriver types.Driver
    switch protocol {
    case types.ProtocolCLI:
        protocolDriver = cli.NewDriver()
    case types.ProtocolSNMP:
        protocolDriver = snmp.NewDriver()
    case types.ProtocolNETCONF:
        protocolDriver = netconf.NewDriver()
    case types.ProtocolGNMI:
        protocolDriver = gnmi.NewDriver()
    }

    // Wrap with vendor adapter
    return vendors.WrapWithAdapter(vendor, protocolDriver), nil
}
```

## Capability Matrix

Defines what each vendor supports:

```go
var CapabilityMatrix = map[types.Vendor]VendorCapabilities{
    types.VendorVSOL: {
        Primary:     types.ProtocolCLI,
        Config:      types.ProtocolCLI,
        Telemetry:   types.ProtocolSNMP,
        Streaming:   false,
        Protocols:   []types.Protocol{types.ProtocolCLI, types.ProtocolSNMP},
    },
    types.VendorNokia: {
        Primary:     types.ProtocolNETCONF,
        Config:      types.ProtocolNETCONF,
        Telemetry:   types.ProtocolGNMI,
        Streaming:   true,
        Protocols:   []types.Protocol{types.ProtocolNETCONF, types.ProtocolGNMI},
    },
    // ... other vendors
}
```

## Interface Hierarchy

```
types.Driver (base)
    │
    ├── Connect(ctx, config) error
    ├── Disconnect(ctx) error
    ├── IsConnected() bool
    ├── CreateSubscriber(ctx, subscriber) (SubscriberResult, error)
    ├── UpdateSubscriber(ctx, subscriber) (SubscriberResult, error)
    ├── DeleteSubscriber(ctx, name) error
    ├── SuspendSubscriber(ctx, name) error
    ├── ResumeSubscriber(ctx, name) error
    ├── GetSubscriberStatus(ctx, name) (SubscriberStatus, error)
    ├── GetSubscriberStats(ctx, name) (SubscriberStats, error)
    └── HealthCheck(ctx) error

types.DriverV2 (OLT-specific, embeds Driver)
    │
    ├── [All Driver methods]
    │
    ├── ONU Discovery
    │   ├── DiscoverONUs(ctx) ([]ONUDiscovery, error)
    │   ├── GetONUList(ctx, filter) ([]ONUInfo, error)
    │   └── GetONUBySerial(ctx, serial) (*ONUInfo, error)
    │
    ├── ONU Management
    │   ├── ProvisionONU(ctx, params) (*ProvisionResult, error)
    │   ├── UpdateONU(ctx, ponPort, onuID, params) error
    │   ├── DeleteONU(ctx, ponPort, onuID, force) error
    │   ├── SuspendONU(ctx, ponPort, onuID) error
    │   ├── ResumeONU(ctx, ponPort, onuID) error
    │   └── RestartONU(ctx, ponPort, onuID) error
    │
    ├── Optical Diagnostics
    │   ├── GetPONPower(ctx, ponPort) (*PONPowerReading, error)
    │   ├── GetONUPower(ctx, ponPort, onuID) (*ONUPowerReading, error)
    │   ├── GetONUDistance(ctx, ponPort, onuID) (int, error)
    │   └── RunDiagnostics(ctx, ponPort, onuID) (*ONUDiagnostics, error)
    │
    ├── Port Management
    │   ├── ListPorts(ctx) ([]PortInfo, error)
    │   └── SetPortState(ctx, port, enabled) error
    │
    ├── VLAN Management
    │   ├── ListVLANs(ctx) ([]VLAN, error)
    │   ├── GetVLAN(ctx, vlanID) (*VLAN, error)
    │   ├── CreateVLAN(ctx, vlan) error
    │   └── DeleteVLAN(ctx, vlanID, force) error
    │
    ├── Service Ports
    │   ├── ListServicePorts(ctx) ([]ServicePort, error)
    │   ├── AddServicePort(ctx, servicePort) error
    │   └── DeleteServicePort(ctx, ponPort, onuID) error
    │
    ├── Profiles
    │   ├── ApplyProfile(ctx, ponPort, onuID, profile) error
    │   └── BulkProvision(ctx, params) ([]ProvisionResult, error)
    │
    └── Status & Alarms
        ├── GetAlarms(ctx) ([]OLTAlarm, error)
        └── GetOLTStatus(ctx) (*OLTStatus, error)
```

## Executor Interfaces

Optional interfaces for direct protocol access:

```go
// CLIExecutor provides raw CLI command execution
type CLIExecutor interface {
    ExecCommand(ctx context.Context, command string) (string, error)
    ExecCommands(ctx context.Context, commands []string) ([]string, error)
}

// SNMPExecutor provides raw SNMP operations
type SNMPExecutor interface {
    GetSNMP(ctx context.Context, oid string) (interface{}, error)
    WalkSNMP(ctx context.Context, oid string) (map[string]interface{}, error)
    BulkGetSNMP(ctx context.Context, oids []string) (map[string]interface{}, error)
}
```

## Data Flow Example

Provisioning an ONU on V-SOL:

```
Application                Factory              CLI Driver           V-SOL Adapter
    │                         │                     │                     │
    │  NewDriver(vsol, cli)   │                     │                     │
    │────────────────────────>│                     │                     │
    │                         │  create CLI driver  │                     │
    │                         │────────────────────>│                     │
    │                         │  wrap with adapter  │                     │
    │                         │─────────────────────────────────────────->│
    │  <driver>               │                     │                     │
    │<────────────────────────│                     │                     │
    │                         │                     │                     │
    │  Connect(config)        │                     │                     │
    │─────────────────────────────────────────────────────────────────────>
    │                         │                     │  SSH connect        │
    │                         │                     │<────────────────────│
    │                         │                     │  session ready      │
    │                         │                     │────────────────────>│
    │  ok                     │                     │                     │
    │<─────────────────────────────────────────────────────────────────────
    │                         │                     │                     │
    │  ProvisionONU(params)   │                     │                     │
    │─────────────────────────────────────────────────────────────────────>
    │                         │                     │                     │
    │                         │                     │  interface gpon 0/1 │
    │                         │                     │<────────────────────│
    │                         │                     │  onu add 6 ...      │
    │                         │                     │<────────────────────│
    │                         │                     │  onu 6 profile ...  │
    │                         │                     │<────────────────────│
    │                         │                     │  exit               │
    │                         │                     │<────────────────────│
    │                         │                     │                     │
    │  ProvisionResult        │                     │                     │
    │<─────────────────────────────────────────────────────────────────────
```

## See Also

- [[Driver Interface|Driver-Interface]] - Complete interface reference
- [[Protocol-CLI]] - CLI driver details
- [[Extending]] - Adding new vendor adapters
