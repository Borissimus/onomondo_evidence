# Sanitized Modem-Native MQTTS Evidence

## Purpose

Verify the device application channel through the cellular modem itself rather
than through the laptop's ordinary Internet connection.

## Validated path

```text
VPS backend
    ↕ MQTTS with per-device credentials
mobile packet-data network
    ↕
SIMCom A7670E native TLS/MQTT stack
    ↕ UART / AT
reference device agent
```

The reference agent ran on a laptop and controlled the modem through an FTDI
USB-UART adapter. The same transport contract is intended for a future MCU
implementation.

## Observations

- TLS server authentication and hostname validation succeeded against the
  deployment CA.
- Only MQTTS was externally reachable; plaintext MQTT was not exposed.
- The broker authenticated a unique device identity and enforced topic ACLs.
- A diagnostic command travelled from the management API through the worker and
  broker to the modem-connected agent, then returned a normalized result.
- Command IDs, expiration, QoS 1 delivery, and persistent deduplication were
  exercised.
- During a profile switch, the old PDP and MQTT session were interrupted.
- After LTE registration and PDP activation on the new profile, the modem-native
  MQTTS connection recovered automatically.
- Backend operation state and audit history survived the temporary device
  disconnect.

## Security boundary

The device received only typed, allowlisted commands and its own MQTT
credential. It did not receive the Onomondo organization API key and did not
expose a remote raw-AT, APDU, or arbitrary upstream-JSON interface.

Hostnames, addresses, credentials, device identifiers, and raw modem traces are
omitted from this public record.

## Sanitized excerpts from actual test runs

These excerpts are copied from our saved execution records. Those records
already condense repeated polling and some responses; they are not complete
raw terminal captures. Status arrows and observation summaries below retain
the source notation. No missing responses or timestamps have been reconstructed.
Only selected fenced blocks are reproduced; intervening commentary is omitted.

Identifiers, hostnames, and secret-file paths are replaced by stable placeholders.
`<PROFILE_A_ICCID>` and `<BASELINE_ICCID>` refer to the same profiles across
these evidence files. Each `<ORDER_ID_NN>` consistently identifies one order.
`<API_KEY_FILE>` and activation-code-file placeholders denote paths, not secrets.
The command excerpts are records for inspection, not executable instructions.

### Modem-native diagnostic round trip

Source: `HARDWARE.md`, section “Modem-native MQTTS validation — 2026-10-05”.

```text
A7670E firmware -> <MODEM_FIRMWARE_VERSION>
modem TLS/MQTT -> connected to <MQTT_BROKER_HOST>:8883
VPS presence -> <DEVICE_ID_1> data_connected
periodic UART telemetry -> succeeded, registered_roaming, packetAttached=true, CSQ 28
VPS diagnostics command -> <COMMAND_ID_1>
modem-carried command/result -> succeeded, registered_roaming, packetAttached=true
```

The source states that the agent used `AGENT_NETWORK_TRANSPORT=modem`, with
neither host PPP nor host MQTT. This excerpt records the diagnostic round trip;
it is not a trace of profile downloading or an MQTT reconnect after a switch.
The profile lifecycle and CMP retest excerpts above are separate executions.
