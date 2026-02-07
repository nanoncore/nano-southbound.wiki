# CLI Protocol

The CLI driver provides SSH-based command-line interface access to network equipment.

## Overview

| Property | Value |
|----------|-------|
| Package | `github.com/nanoncore/nano-southbound/drivers/cli` |
| Default Port | 22 (SSH) |
| Auth Methods | Password, Keyboard-Interactive |
| Primary Use | Configuration, provisioning, write operations |

## Features

- SSH client with multiple authentication methods
- Expect-like session handling for command/response matching
- Vendor-specific prompt detection
- Command chaining and batching
- Special handling for non-compliant SSH implementations (V-SOL)

## Usage

### Basic Connection

```go
import (
    southbound "github.com/nanoncore/nano-southbound"
    "github.com/nanoncore/nano-southbound/types"
)

driver, _ := southbound.NewDriver(types.VendorVSOL, types.ProtocolCLI)

config := types.EquipmentConfig{
    Address:  "10.0.0.254",
    Port:     22,
    Username: "admin",
    Password: "mypassword",
    Timeout:  30 * time.Second,
}

err := driver.Connect(ctx, config)
```

### With Enable Password

Some vendors require an enable password for privileged mode:

```go
config := types.EquipmentConfig{
    Address:        "10.0.0.254",
    Port:           22,
    Username:       "admin",
    Password:       "userpass",
    EnablePassword: "enablepass",
}
```

### Raw CLI Access

If the driver implements `CLIExecutor`, you can run raw commands:

```go
if cli, ok := driver.(types.CLIExecutor); ok {
    output, err := cli.ExecCommand(ctx, "show onu info all")
    if err != nil {
        log.Fatal(err)
    }
    fmt.Println(output)
}
```

### Multiple Commands

```go
if cli, ok := driver.(types.CLIExecutor); ok {
    commands := []string{
        "configure terminal",
        "interface gpon 0/1",
        "show onu info all",
        "exit",
        "exit",
    }
    outputs, err := cli.ExecCommands(ctx, commands)
    for i, output := range outputs {
        fmt.Printf("Command %d: %s\n", i, output)
    }
}
```

## Implementation Details

### ExpectSession

The CLI driver uses an expect-like session for command/response handling:

```go
// drivers/cli/expect.go
type ExpectSession struct {
    conn    net.Conn
    reader  *bufio.Reader
    writer  io.Writer
    timeout time.Duration
}

// Send command and wait for prompt
func (s *ExpectSession) SendAndExpect(cmd string, prompts []string) (string, error) {
    // Send command
    s.writer.Write([]byte(cmd + "\n"))

    // Read until prompt
    return s.ReadUntilPrompt(prompts)
}
```

### Prompt Detection

Different vendors use different prompts:

| Vendor | User Mode | Privileged Mode | Config Mode |
|--------|-----------|-----------------|-------------|
| V-SOL | `>` | `#` | `(config)#` |
| Huawei | `>` | `#` | `]` |
| Cisco | `>` | `#` | `(config)#` |

### CLI Mode Transitions

```
User Mode (>)
    │
    │ enable
    ▼
Privileged Mode (#)
    │
    │ configure terminal
    ▼
Config Mode (config)#
    │
    │ interface gpon 0/1
    ▼
Interface Mode (config-pon-0/1)#
```

## Vendor-Specific Behavior

### V-SOL

V-SOL OLTs have non-compliant SSH implementations:

```go
// Special handling in cli/driver.go
if vendor == types.VendorVSOL {
    // V-SOL only supports password auth, not keyboard-interactive
    config.Auth = []ssh.AuthMethod{
        ssh.Password(password),
    }
    // V-SOL may require legacy key exchange algorithms
    config.KeyExchanges = append(config.KeyExchanges, "diffie-hellman-group1-sha1")
}
```

### Huawei

Huawei uses angle brackets for some prompts:

```go
// Huawei prompt patterns
var huaweiPrompts = []string{
    ">",           // User mode
    "#",           // Privileged mode
    "]",           // Config mode (e.g., [Switch-Ethernet0/0/1])
}
```

## Error Handling

The CLI driver provides structured errors:

```go
output, err := cli.ExecCommand(ctx, "invalid command")
if err != nil {
    if strings.Contains(output, "Error:") {
        // Device returned an error
        fmt.Printf("Device error: %s\n", output)
    }
    if errors.Is(err, context.DeadlineExceeded) {
        // Command timed out
        fmt.Println("Command timed out")
    }
}
```

## Configuration Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `Address` | string | required | OLT IP address |
| `Port` | int | 22 | SSH port |
| `Username` | string | required | SSH username |
| `Password` | string | required | SSH password |
| `EnablePassword` | string | "" | Privileged mode password |
| `Timeout` | Duration | 30s | Command timeout |

## Timeouts

The CLI driver uses multiple timeout levels:

1. **Connection timeout**: Time to establish SSH connection
2. **Command timeout**: Time to wait for command response
3. **Session timeout**: Overall session timeout

```go
config := types.EquipmentConfig{
    Timeout: 60 * time.Second, // Connection timeout
}

// Per-command timeout via context
ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
defer cancel()
output, err := cli.ExecCommand(ctx, "show onu info all")
```

## Troubleshooting

### Connection Refused

```
Error: dial tcp 10.0.0.254:22: connection refused
```

**Causes:**
- SSH not enabled on device
- Firewall blocking port 22
- Wrong IP address

### Authentication Failed

```
Error: ssh: unable to authenticate
```

**Causes:**
- Wrong username/password
- Account locked
- SSH key required (not supported by all vendors)

### Command Timeout

```
Error: context deadline exceeded
```

**Causes:**
- Command taking too long
- Prompt not detected
- Network latency

**Solution:** Increase timeout or check prompt patterns.

### Unexpected Prompt

```
Error: unexpected prompt received
```

**Causes:**
- Vendor-specific prompt not recognized
- Device in unexpected mode

**Solution:** Check vendor adapter prompt patterns.

## See Also

- [[Architecture]] - System design
- [[Vendor-VSOL]] - V-SOL specific behavior
- [[Protocol-SNMP]] - Alternative for read operations
