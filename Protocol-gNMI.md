# gNMI Protocol

The gNMI driver provides gRPC-based streaming telemetry and configuration using the gNMI protocol.

## Overview

| Property | Value |
|----------|-------|
| Package | `github.com/nanoncore/nano-southbound/drivers/gnmi` |
| Default Port | 9339 (varies by vendor) |
| Standards | OpenConfig gNMI |
| Primary Use | Streaming telemetry, Nokia/Cisco/Juniper |

## Features

- gRPC transport with TLS
- Streaming subscriptions (on-change, sample, target-defined)
- Path encoding/decoding
- Metadata handling
- Bidirectional streaming

## Supported Vendors

| Vendor | gNMI Support | Port |
|--------|--------------|------|
| Nokia | Full | 57400 |
| Cisco | Full | 9339 |
| Juniper | Full | 32767 |

## Usage

### Basic Connection

```go
import (
    southbound "github.com/nanoncore/nano-southbound"
    "github.com/nanoncore/nano-southbound/types"
)

driver, _ := southbound.NewDriver(types.VendorNokia, types.ProtocolGNMI)

config := types.EquipmentConfig{
    Address:       "10.0.0.1",
    Port:          57400,
    Username:      "admin",
    Password:      "password",
    TLSEnabled:    true,
    TLSSkipVerify: true,
}

err := driver.Connect(ctx, config)
```

### With Certificates

```go
config := types.EquipmentConfig{
    Address:       "10.0.0.1",
    Port:          57400,
    Username:      "admin",
    Password:      "password",
    TLSEnabled:    true,
    TLSSkipVerify: false,
    TLSCertFile:   "/path/to/client.crt",
    TLSKeyFile:    "/path/to/client.key",
    TLSCAFile:     "/path/to/ca.crt",
}
```

## gNMI Operations

### Capabilities

Query device capabilities:

```go
caps, err := gnmiDriver.Capabilities(ctx)
for _, model := range caps.SupportedModels {
    fmt.Printf("Model: %s v%s\n", model.Name, model.Version)
}
```

### Get

Retrieve data at a path:

```go
path := &gnmi.Path{
    Elem: []*gnmi.PathElem{
        {Name: "interfaces"},
        {Name: "interface", Key: map[string]string{"name": "eth0"}},
        {Name: "state"},
    },
}

response, err := gnmiDriver.Get(ctx, path)
```

### Set

Modify configuration:

```go
update := &gnmi.Update{
    Path: &gnmi.Path{
        Elem: []*gnmi.PathElem{
            {Name: "interfaces"},
            {Name: "interface", Key: map[string]string{"name": "eth0"}},
            {Name: "config"},
            {Name: "description"},
        },
    },
    Val: &gnmi.TypedValue{
        Value: &gnmi.TypedValue_StringVal{StringVal: "Management Interface"},
    },
}

response, err := gnmiDriver.Set(ctx, []*gnmi.Update{update}, nil, nil)
```

### Subscribe

Stream telemetry:

```go
// Create subscription
sub := &gnmi.SubscribeRequest{
    Request: &gnmi.SubscribeRequest_Subscribe{
        Subscribe: &gnmi.SubscriptionList{
            Mode: gnmi.SubscriptionList_STREAM,
            Subscription: []*gnmi.Subscription{
                {
                    Path: &gnmi.Path{
                        Elem: []*gnmi.PathElem{
                            {Name: "interfaces"},
                            {Name: "interface"},
                            {Name: "state"},
                            {Name: "counters"},
                        },
                    },
                    Mode:           gnmi.SubscriptionMode_SAMPLE,
                    SampleInterval: 10 * time.Second.Nanoseconds(),
                },
            },
        },
    },
}

// Stream handler
stream, err := gnmiDriver.Subscribe(ctx, sub)
for {
    response, err := stream.Recv()
    if err != nil {
        break
    }
    for _, update := range response.GetUpdate().GetUpdate() {
        fmt.Printf("Path: %s, Value: %v\n",
            pathToString(update.Path),
            update.Val)
    }
}
```

## Subscription Modes

| Mode | Description | Use Case |
|------|-------------|----------|
| `SAMPLE` | Periodic samples at interval | Counters, statistics |
| `ON_CHANGE` | Updates when value changes | State changes |
| `TARGET_DEFINED` | Device decides | Mixed |

## Path Encoding

### String to Path

```go
func StringToPath(s string) *gnmi.Path {
    // "/interfaces/interface[name=eth0]/state/counters"
    path := &gnmi.Path{}
    parts := strings.Split(s, "/")

    for _, part := range parts {
        if part == "" {
            continue
        }
        elem := &gnmi.PathElem{Name: part}

        // Parse key-value pairs
        if idx := strings.Index(part, "["); idx > 0 {
            elem.Name = part[:idx]
            elem.Key = parseKeys(part[idx:])
        }

        path.Elem = append(path.Elem, elem)
    }
    return path
}
```

### Path to String

```go
func PathToString(path *gnmi.Path) string {
    var parts []string
    for _, elem := range path.Elem {
        s := elem.Name
        for k, v := range elem.Key {
            s += fmt.Sprintf("[%s=%s]", k, v)
        }
        parts = append(parts, s)
    }
    return "/" + strings.Join(parts, "/")
}
```

## Common Paths

### Interface Counters

```
/interfaces/interface[name=*]/state/counters/in-octets
/interfaces/interface[name=*]/state/counters/out-octets
/interfaces/interface[name=*]/state/counters/in-errors
/interfaces/interface[name=*]/state/counters/out-errors
```

### System Information

```
/system/state/hostname
/system/state/current-datetime
/system/memory/state/used
/system/cpus/cpu[index=*]/state/utilization
```

### Nokia ISAM Specific

```
/nokia-sros:state/router/interface/statistics
/nokia-sros:state/service/vpls/subscriber-host
```

## Configuration Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `Address` | string | required | Device IP address |
| `Port` | int | 9339 | gNMI port |
| `Username` | string | required | gRPC username |
| `Password` | string | required | gRPC password |
| `TLSEnabled` | bool | true | Enable TLS |
| `Timeout` | Duration | 30s | Operation timeout |

## Error Handling

```go
response, err := gnmiDriver.Get(ctx, path)
if err != nil {
    if status.Code(err) == codes.NotFound {
        fmt.Println("Path not found")
    } else if status.Code(err) == codes.PermissionDenied {
        fmt.Println("Access denied")
    } else {
        fmt.Printf("gNMI error: %v\n", err)
    }
}
```

## gRPC Status Codes

| Code | Meaning |
|------|---------|
| `OK` | Success |
| `NotFound` | Path doesn't exist |
| `InvalidArgument` | Invalid path or value |
| `PermissionDenied` | Access denied |
| `Unavailable` | Service unavailable |
| `DeadlineExceeded` | Timeout |

## Troubleshooting

### Connection Failed

```
Error: connection refused
```

**Causes:**
- gNMI not enabled
- Wrong port
- TLS required but not configured

### Certificate Error

```
Error: certificate verify failed
```

**Causes:**
- Self-signed certificate
- Wrong CA
- Certificate expired

**Solution:** Use `TLSSkipVerify: true` for testing, or provide correct CA.

### Path Not Found

```
Error: rpc error: code = NotFound
```

**Causes:**
- Wrong path syntax
- Path not supported by device
- Missing YANG model

## See Also

- [[Protocol-NETCONF]] - Alternative for configuration
- [[Vendor-Comparison]] - gNMI support by vendor
- [[Architecture]] - Protocol driver design
