# Onomondo SGP.32 PoC — Public Evidence

This repository contains the sanitized architecture summary and representative
validation evidence for an end-to-end Onomondo SGP.32 proof of concept.

The PoC demonstrates a trusted VPS backend, a physical Onomondo eUICC, a SIMCom
A7670E cellular modem, and a reference device agent communicating over MQTTS.
It validates profile lifecycle operations while keeping the organization API
credential off the IoT device.

## Documents

- [System architecture and validation summary](docs/SYSTEM_VALIDATION_SUMMARY_EN.md)
- [Profile lifecycle evidence](evidence/PROFILE_LIFECYCLE.md)
- [Connectivity and rollback evidence](evidence/CONNECTIVITY_AND_ROLLBACK.md)
- [Modem-native MQTTS evidence](evidence/MQTT_MODEM_TRANSPORT.md)

## Evidence policy

The material is intentionally concise and sanitized. It records observable
results and test boundaries without publishing:

- EIDs, ICCIDs, IMSIs, IMEIs, or internal order identifiers;
- activation codes, API keys, passwords, certificates, or private keys;
- production hostnames, IP addresses, server paths, or firewall configuration;
- raw ASN.1, opaque diagnostic payloads, or repeated polling output.

The evidence supports the stated PoC conclusions. It is not a GSMA conformance
certificate, a production security audit, or a performance benchmark.
