# NETCONF Protocol

The NETCONF driver provides YANG-based configuration and management using the NETCONF protocol.

## Overview

| Property | Value |
|----------|-------|
| Package | `github.com/nanoncore/nano-southbound/drivers/netconf` |
| Default Port | 830 (SSH subsystem) |
| Standards | RFC 6241, RFC 6242 |
| Primary Use | Configuration, Nokia/Cisco/Juniper devices |

## Features

- NETCONF 1.0 and 1.1 support
- SSH transport with subsystem
- Capability negotiation
- XML/YANG data modeling
- Get, Get-Config, Edit-Config operations
- Broadband Forum YANG support

## Supported Vendors

| Vendor | NETCONF Support | YANG Models |
|--------|-----------------|-------------|
| Nokia | Full | Nokia proprietary + BBF |
| Cisco | Full | IOS-XR, IOS-XE YANG |
| Juniper | Full | Juniper + OpenConfig |
| Adtran | Full | BBF YANG |
| Calix | Full | AXOS YANG |
| Ericsson | Partial | Ericsson proprietary |

## Usage

### Basic Connection

```go
import (
    southbound "github.com/nanoncore/nano-southbound"
    "github.com/nanoncore/nano-southbound/types"
)

driver, _ := southbound.NewDriver(types.VendorNokia, types.ProtocolNETCONF)

config := types.EquipmentConfig{
    Address:  "10.0.0.1",
    Port:     830,
    Username: "admin",
    Password: "password",
    Timeout:  30 * time.Second,
}

err := driver.Connect(ctx, config)
```

### With TLS

```go
config := types.EquipmentConfig{
    Address:       "10.0.0.1",
    Port:          830,
    Username:      "admin",
    Password:      "password",
    TLSEnabled:    true,
    TLSSkipVerify: false,
    TLSCertFile:   "/path/to/cert.pem",
    TLSKeyFile:    "/path/to/key.pem",
    TLSCAFile:     "/path/to/ca.pem",
}
```

## NETCONF Operations

### Capability Exchange

On connection, NETCONF exchanges capabilities:

```xml
<!-- Client hello -->
<hello xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
  <capabilities>
    <capability>urn:ietf:params:netconf:base:1.0</capability>
    <capability>urn:ietf:params:netconf:base:1.1</capability>
  </capabilities>
</hello>

<!-- Server hello -->
<hello xmlns="urn:ietf:params:xml:ns:netconf:base:1.0">
  <capabilities>
    <capability>urn:ietf:params:netconf:base:1.0</capability>
    <capability>urn:ietf:params:netconf:capability:writable-running:1.0</capability>
    <capability>urn:ietf:params:netconf:capability:candidate:1.0</capability>
    ...
  </capabilities>
  <session-id>12345</session-id>
</hello>
```

### Get Operation

Retrieve operational data:

```xml
<rpc xmlns="urn:ietf:params:xml:ns:netconf:base:1.0" message-id="1">
  <get>
    <filter type="subtree">
      <interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces"/>
    </filter>
  </get>
</rpc>
```

### Get-Config Operation

Retrieve configuration:

```xml
<rpc xmlns="urn:ietf:params:xml:ns:netconf:base:1.0" message-id="2">
  <get-config>
    <source>
      <running/>
    </source>
    <filter type="subtree">
      <system xmlns="urn:ietf:params:xml:ns:yang:ietf-system"/>
    </filter>
  </get-config>
</rpc>
```

### Edit-Config Operation

Modify configuration:

```xml
<rpc xmlns="urn:ietf:params:xml:ns:netconf:base:1.0" message-id="3">
  <edit-config>
    <target>
      <running/>
    </target>
    <config>
      <interfaces xmlns="urn:ietf:params:xml:ns:yang:ietf-interfaces">
        <interface>
          <name>eth0</name>
          <description>Management Interface</description>
        </interface>
      </interfaces>
    </config>
  </edit-config>
</rpc>
```

## YANG Models

### Broadband Forum (BBF)

nano-southbound includes BBF YANG definitions for PON access:

```go
// drivers/netconf/bbf_yang.go

// BBF ONT management
const BBFONTPath = "/bbf-xpon:xpon/onus/onu"

// BBF VLAN configuration
const BBFVLANPath = "/bbf-l2-fwd:forwarding/forwarders/forwarder"
```

### Vendor-Specific YANG

Each vendor has custom YANG paths:

```go
// Nokia ISAM
const NokiaONTPath = "/nokia-sros:configure/service/vprn/subscriber-interface"

// Cisco IOS-XR
const CiscoONTPath = "/Cisco-IOS-XR-subscriber-pta-cfg:subscriber"
```

## Message Framing

### NETCONF 1.0

Uses `]]>]]>` delimiter:

```
<rpc>...</rpc>
]]>]]>
```

### NETCONF 1.1

Uses chunked framing:

```
#<length>
<data>
#<length>
<data>
##
```

## Implementation Details

### Session Management

```go
type NetconfSession struct {
    conn       net.Conn
    msgID      uint64
    capabilities []string
    version    string  // "1.0" or "1.1"
}

func (s *NetconfSession) SendRPC(rpc string) (string, error) {
    s.msgID++
    // Frame message based on version
    if s.version == "1.1" {
        return s.sendChunked(rpc)
    }
    return s.sendDelimited(rpc)
}
```

### XML Parsing

```go
// Parse NETCONF response
type RPCReply struct {
    XMLName   xml.Name `xml:"rpc-reply"`
    MessageID string   `xml:"message-id,attr"`
    Data      []byte   `xml:",innerxml"`
    OK        *struct{} `xml:"ok"`
    Errors    []RPCError `xml:"rpc-error"`
}

type RPCError struct {
    Type     string `xml:"error-type"`
    Tag      string `xml:"error-tag"`
    Severity string `xml:"error-severity"`
    Message  string `xml:"error-message"`
}
```

## Configuration Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `Address` | string | required | Device IP address |
| `Port` | int | 830 | NETCONF port |
| `Username` | string | required | SSH username |
| `Password` | string | required | SSH password |
| `Timeout` | Duration | 30s | Operation timeout |

### TLS Options

| Option | Type | Description |
|--------|------|-------------|
| `TLSEnabled` | bool | Enable TLS transport |
| `TLSSkipVerify` | bool | Skip certificate verification |
| `TLSCertFile` | string | Client certificate path |
| `TLSKeyFile` | string | Client key path |
| `TLSCAFile` | string | CA certificate path |

## Error Handling

NETCONF errors are returned in XML:

```xml
<rpc-reply>
  <rpc-error>
    <error-type>application</error-type>
    <error-tag>invalid-value</error-tag>
    <error-severity>error</error-severity>
    <error-message>Invalid interface name</error-message>
  </rpc-error>
</rpc-reply>
```

```go
reply, err := session.SendRPC(rpc)
if err != nil {
    if rpcErr, ok := err.(*types.RPCError); ok {
        fmt.Printf("NETCONF error: %s (%s)\n", rpcErr.Message, rpcErr.Tag)
    }
}
```

## Troubleshooting

### Connection Failed

```
Error: ssh: unable to authenticate
```

**Causes:**
- Wrong credentials
- NETCONF subsystem not enabled
- SSH not configured for NETCONF

### Capability Mismatch

```
Error: required capability not supported
```

**Causes:**
- Device doesn't support required YANG model
- Version mismatch

### XML Parse Error

```
Error: XML syntax error
```

**Causes:**
- Malformed response
- Encoding issues

## See Also

- [[Protocol-gNMI]] - Alternative for streaming telemetry
- [[Vendor-Comparison]] - NETCONF support by vendor
- [[Architecture]] - Protocol driver design
