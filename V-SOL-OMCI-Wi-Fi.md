# V-SOL OMCI Wi-Fi

This page documents the implemented V-SOL OMCI Wi-Fi adapter behavior in `nano-southbound`.

## Interface

Southbound Wi-Fi is exposed through `types.WifiManager`:

- `GetWifiConfig(ctx, target)`
- `SetWifiConfig(ctx, target, cfg)`
- `SetWifiEnabled(ctx, target, enabled)`

## Target Resolution

Cloud/agent can pass `onuSerial` only.

Adapter resolves target as:

1. use `ponPort + onuId` if provided
2. otherwise resolve coordinates from OLT inventory via serial

Failure mapping:

- ONU missing in inventory => `ONU_NOT_FOUND`
- ONU exists but offline state => `ONU_OFFLINE`

## OMCI Readiness Precheck

Before write operations, adapter enforces OMCI profile readiness:

- checks ONU running config for OMCI Wi-Fi readiness markers
- falls back to profile table check (`show profile onu`)
- fails closed with `PROFILE_NOT_OMCI_READY` when unresolved

Lab/test bypass is supported via metadata:

- `skip_omci_profile_check=true`

## Command Profile Resolution (Vendor/Model/Firmware Aware)

Adapter supports multiple CLI syntax families:

- `legacy` profile (`onu <id> wifi ...`)
- `pri` profile (`onu <id> pri wifi_ssid ...`, `wifi_switch ...`)

Resolution order:

1. forced metadata override (`wifi_command_profile`)
2. cache lookup
3. model/firmware hint (e.g. `V1600G`, `V2.1.6R` => `pri`)
4. live CLI probe (`onu <id> pri ?` then `onu <id> wifi ?`)
5. fail closed with `UNSUPPORTED_OPERATION`

This provides scalable support across vendor/model/firmware variants.

## Apply Semantics and Atomicity

Write flow executes ordered steps with per-step events:

- `PROFILE_OMCI_PRECHECK`
- `ENTER_CONFIG`
- `ENTER_PON_INTERFACE`
- `SET_SSID`
- `SET_PASSWORD` (legacy only when password provided)
- `ENABLE_WIFI`
- `EXIT_INTERFACE`
- `COMMIT`

Partial success behavior:

- if a later step fails after earlier successful steps => `PARTIAL_APPLY`
- `failedStep` is populated
- events include step-level success/failure

## Timeout Strategy

Per-step timeout is enforced (`30s`).

If a step times out:

- result `ok=false`
- `errorCode=COMMAND_TIMEOUT`
- `failedStep=<step>`

## Readback and Verification Truthfulness

Readback is gated by metadata:

- `omci_wifi_readback=true` enables readback attempts

Rules:

- `observedConfig` only returned when parser can extract readback safely
- when readback unavailable, returns `READBACK_UNAVAILABLE`
- apply+verify can downgrade to failure when readback mismatches expected state

Observed fields:

- `observedConfig`
- `observedSource=OMCI_READBACK`
- `observedAt`

## Metadata Knobs

Supported metadata keys:

- `wifi_command_profile`
- `model`
- `firmware`
- `omci_wifi_readback`
- `skip_omci_profile_check`
- `wifi_pri_country`
- `wifi_pri_channel`
- `wifi_pri_standard`
- `wifi_pri_power`
- `wifi_pri_width`

## Security

Password values are redacted from:

- raw CLI output
- failure reasons
- step detail text

Patterns redacted include:

- `wifi password ...`
- `shared_key ...`

## Tests

Primary coverage:

- `vendors/vsol/wifi_test.go`

Includes cases for:

- success (`legacy` and `pri` paths)
- profile-not-ready
- command-profile auto-resolution and fail-closed behavior
- partial apply on SSID/password/enable phases
- timeout on command/step
- readback unavailable/success/parser-unavailable/error
- verify mismatch handling
- secret redaction

## Source References

- `nano-southbound/types/wifi.go`
- `nano-southbound/vendors/vsol/wifi.go`
- `nano-southbound/vendors/vsol/wifi_test.go`
- `nano-southbound/docs/omci-wifi-spec.md`
