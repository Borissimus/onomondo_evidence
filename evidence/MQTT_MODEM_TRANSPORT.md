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
