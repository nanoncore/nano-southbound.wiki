# Extending nano-southbound

This guide explains how to add support for new vendors in nano-southbound.

## Overview

Adding a new vendor requires:

1. Define vendor constant
2. Create vendor adapter package
3. Implement required interfaces
4. Register in factory
5. Add tests

## Step 1: Define Vendor Constant

Add the vendor to `types/enums.go`:

```go
const (
    // ... existing vendors
    VendorNewVendor Vendor = "newvendor"
)
```

## Step 2: Create Adapter Package

Create a new package under `vendors/`:

```
vendors/
└── newvendor/
    ├── adapter.go          # Main adapter implementation
    ├── snmp_oids.go        # SNMP OID constants (if applicable)
    ├── cli_commands.go     # CLI command builders (if applicable)
    └── adapter_test.go     # Unit tests
```

## Step 3: Implement Adapter

### Basic Structure

```go
// vendors/newvendor/adapter.go
package newvendor

import (
    "context"
    "github.com/nanoncore/nano-southbound/types"
)

// Adapter implements the vendor-specific logic
type Adapter struct {
    cliExecutor  types.CLIExecutor
    snmpExecutor types.SNMPExecutor
    connected    bool
}

// NewAdapter creates a new adapter instance
func NewAdapter(cli types.CLIExecutor, snmp types.SNMPExecutor) *Adapter {
    return &Adapter{
        cliExecutor:  cli,
        snmpExecutor: snmp,
    }
}
```

### Implement Driver Interface

```go
func (a *Adapter) Connect(ctx context.Context, config types.EquipmentConfig) error {
    // Vendor-specific connection setup
    // Usually delegates to CLI or SNMP executor
    return nil
}

func (a *Adapter) Disconnect(ctx context.Context) error {
    a.connected = false
    return nil
}

func (a *Adapter) IsConnected() bool {
    return a.connected
}

func (a *Adapter) HealthCheck(ctx context.Context) error {
    // Verify connection is working
    _, err := a.snmpExecutor.GetSNMP(ctx, "1.3.6.1.2.1.1.1.0")
    return err
}
```

### Implement DriverV2 Interface

```go
func (a *Adapter) DiscoverONUs(ctx context.Context) ([]types.ONUDiscovery, error) {
    // Vendor-specific ONU discovery
    // Example using CLI:
    output, err := a.cliExecutor.ExecCommand(ctx, "show onu autofind all")
    if err != nil {
        return nil, err
    }
    return a.parseAutoFind(output), nil
}

func (a *Adapter) GetONUList(ctx context.Context, filter *types.ONUFilter) ([]types.ONUInfo, error) {
    // Get ONU list via SNMP (preferred) or CLI
    if a.snmpExecutor != nil {
        return a.getONUListSNMP(ctx)
    }
    return a.getONUListCLI(ctx)
}

func (a *Adapter) ProvisionONU(ctx context.Context, params types.ProvisionParams) (*types.ProvisionResult, error) {
    // Build and execute provisioning commands
    commands := a.buildProvisionCommands(params)
    _, err := a.cliExecutor.ExecCommands(ctx, commands)
    if err != nil {
        return nil, err
    }
    return &types.ProvisionResult{
        PONPort: params.PONPort,
        ONUID:   params.ONUID,
        Serial:  params.Serial,
        Success: true,
    }, nil
}

// Implement remaining DriverV2 methods...
```

### SNMP OID Constants

```go
// vendors/newvendor/snmp_oids.go
package newvendor

const (
    // Enterprise OID
    EnterpriseOID = "1.3.6.1.4.1.12345"

    // ONU Information Table
    OIDONUSerial = EnterpriseOID + ".1.1.2.1.5"
    OIDONUModel  = EnterpriseOID + ".1.1.2.1.6"
    OIDONURxPower = EnterpriseOID + ".1.1.3.1.7"
    // ... more OIDs
)
```

### CLI Command Builders

```go
// vendors/newvendor/cli_commands.go
package newvendor

import "fmt"

func (a *Adapter) buildProvisionCommands(params types.ProvisionParams) []string {
    return []string{
        fmt.Sprintf("interface gpon %s", params.PONPort),
        fmt.Sprintf("onu add %d sn %s", params.ONUID, params.Serial),
        "exit",
    }
}

func (a *Adapter) buildDeleteCommands(ponPort string, onuID int) []string {
    return []string{
        fmt.Sprintf("interface gpon %s", ponPort),
        fmt.Sprintf("no onu %d", onuID),
        "exit",
    }
}
```

## Step 4: Register in Factory

Update `factory.go`:

```go
import "github.com/nanoncore/nano-southbound/vendors/newvendor"

var CapabilityMatrix = map[types.Vendor]VendorCapabilities{
    // ... existing vendors
    types.VendorNewVendor: {
        Primary:   types.ProtocolCLI,
        Config:    types.ProtocolCLI,
        Telemetry: types.ProtocolSNMP,
        Streaming: false,
        Protocols: []types.Protocol{
            types.ProtocolCLI,
            types.ProtocolSNMP,
        },
    },
}

func createAdapter(vendor types.Vendor, cli types.CLIExecutor, snmp types.SNMPExecutor) types.Driver {
    switch vendor {
    // ... existing cases
    case types.VendorNewVendor:
        return newvendor.NewAdapter(cli, snmp)
    }
    return nil
}
```

## Step 5: Add Tests

### Unit Tests

```go
// vendors/newvendor/adapter_test.go
package newvendor

import (
    "context"
    "testing"
)

func TestParseAutoFind(t *testing.T) {
    adapter := &Adapter{}

    output := `
ONU Serial      PON Port   Model
---------------------------------
ABCD12345678    0/1        SomeModel
`
    discoveries := adapter.parseAutoFind(output)

    if len(discoveries) != 1 {
        t.Errorf("expected 1 discovery, got %d", len(discoveries))
    }
    if discoveries[0].Serial != "ABCD12345678" {
        t.Errorf("expected serial ABCD12345678, got %s", discoveries[0].Serial)
    }
}

func TestBuildProvisionCommands(t *testing.T) {
    adapter := &Adapter{}

    params := types.ProvisionParams{
        PONPort: "0/1",
        ONUID:   6,
        Serial:  "ABCD12345678",
    }

    commands := adapter.buildProvisionCommands(params)

    expected := []string{
        "interface gpon 0/1",
        "onu add 6 sn ABCD12345678",
        "exit",
    }

    for i, cmd := range commands {
        if cmd != expected[i] {
            t.Errorf("command %d: expected %q, got %q", i, expected[i], cmd)
        }
    }
}
```

### Integration Tests

```go
// vendors/newvendor/adapter_integration_test.go
//go:build integration

package newvendor

import (
    "context"
    "os"
    "testing"
)

func TestIntegration_GetONUList(t *testing.T) {
    address := os.Getenv("NEWVENDOR_OLT_ADDRESS")
    if address == "" {
        t.Skip("NEWVENDOR_OLT_ADDRESS not set")
    }

    // Create real adapter and test
    // ...
}
```

## Best Practices

### Error Handling

Use structured errors:

```go
func (a *Adapter) ProvisionONU(ctx context.Context, params types.ProvisionParams) (*types.ProvisionResult, error) {
    _, err := a.cliExecutor.ExecCommand(ctx, cmd)
    if err != nil {
        if strings.Contains(err.Error(), "already exists") {
            return nil, &types.HumanError{
                Code:        types.ErrCodeONUExists,
                Message:     "ONU already provisioned",
                Recoverable: false,
            }
        }
        return nil, fmt.Errorf("provision failed: %w", err)
    }
    // ...
}
```

### SNMP Value Parsing

Handle vendor-specific formats:

```go
// Common utility in vendors/common/snmp.go
func ParseOpticalValue(s string) (float64, error) {
    // Handle different formats:
    // V-SOL: "-25.850(dBm)"
    // Huawei: integer in 0.01 dBm
    // etc.
}
```

### CLI Prompt Handling

Different vendors use different prompts:

```go
var prompts = map[types.Vendor][]string{
    types.VendorVSOL:      {">", "#", "(config)#"},
    types.VendorHuawei:    {">", "#", "]"},
    types.VendorNewVendor: {">", "#", "(config)#"},
}
```

## Testing Checklist

Before submitting a new vendor adapter:

- [ ] Unit tests for parsing functions
- [ ] Unit tests for command builders
- [ ] Mock executor tests
- [ ] Integration tests (if access to real device)
- [ ] Documentation in wiki

## See Also

- [[Architecture]] - System design
- [[Driver-Interface]] - Interface reference
- [[Vendor-Comparison]] - Compare implementations
