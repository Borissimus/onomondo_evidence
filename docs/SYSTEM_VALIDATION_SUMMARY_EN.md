# Onomondo SGP.32: System Architecture and Validation Summary

## 1. PoC scope and architectural view

### 1.1 What we set out to prove

Our PoC tests a specific architectural hypothesis: **SGP.32 profile lifecycle
management can be offered to an IoT fleet without placing the organization-wide
Onomondo credential or unrestricted eSIM control on each device.**

Our view is that eSIM lifecycle management is a privileged backend capability,
not a general device feature. The IoT device provides the cellular bearer,
reports its connectivity state, and accepts only device-scoped, typed commands.
The trusted backend owns authorization, policy, serialization, upstream API
access, result validation, and the audit trail.

This gives the PoC three practical objectives:

1. **Centralize trust and policy.** Keep the Onomondo organization API key on a
   controlled VPS and prevent devices from submitting arbitrary upstream JSON
   or APDU commands.
2. **Separate the two communication planes.** Treat SGP.32/ESipa profile
   management and the device application's MQTTS channel as independent paths,
   even though both use the same modem and mobile packet-data connection.
3. **Preserve control through a profile switch.** Persist operation state on the
   backend, tolerate temporary loss of device connectivity, validate the signed
   SGP.32 outcome, and allow the device channel to reconnect on the new profile.

### 1.2 PoC overview

![Onomondo SGP.32 PoC architecture](architecture.png)

The blue path is our device application and management channel. It carries
allowlisted commands, results, presence, and network telemetry over MQTTS using
a unique device identity. The green path is the SGP.32 management plane: our
backend creates an order through the Onomondo REST API, and the IPAe inside the
physical eUICC independently retrieves and executes it through the Onomondo
eIM. The backend does not tunnel SGP.32 packages through MQTT.

This separation is deliberate. A working MQTT connection proves application
connectivity, not completion of an SGP.32 order. Conversely, a successful
SGP.32 result proves that the eUICC reached the eIM, not that the customer's
MQTT or business service is reachable. The PoC correlates both views instead of
conflating them.

### 1.3 Scope boundaries

The PoC includes a deployed VPS backend, authenticated HTTPS and MQTTS,
PostgreSQL state and audit history, a physical Onomondo eUICC, a SIMCom modem,
and a laptop-hosted reference agent designed for later MCU porting. It validates
real profile download, enable, connectivity transition, recovery, rollback, and
safe deletion workflows.

The PoC does **not** replace the Onomondo eIM or the IPAe, implement SGP.32 on
the MCU, claim formal GSMA conformance, or claim production-scale performance.
Irreversible trust changes and deletion of the last usable profile remain
intentionally outside physical execution and are blocked or gated by policy.

### 1.4 Terminology

Terms used consistently in this document:

- **IoT device used in this PoC** — a macOS laptop running the Python reference
  device agent, connected through an FTDI USB-UART adapter to a SIMCom A7670E modem
  containing a physical Onomondo eUICC. A microcontroller is the intended future
  host for the same device-side contract, but was not used for this validation;
- **authorized administrator** — a person or external management system calling
  the HTTPS management API after authentication;
- **backend** — the trusted VPS service that stores the Onomondo API key,
  enforces policy, and processes Onomondo orders;
- **mobile network operator** — the MNO/MVNO network on which a profile
  registers; it is not a system user or administrator.

## 2. Implemented architecture

```text
Authorized administrator / management system
                      |
                      | HTTPS :443 + authentication
                      v
+--------------------------- our VPS ----------------------------+
| Caddy TLS reverse proxy                                      |
| Management API → policy → per-EID serialization              |
| Background order worker/poller ↔ PostgreSQL + audit history  |
| Typed Onomondo REST adapter                                  |
| Mosquitto MQTTS broker :8883                                 |
+-------------|-------------------------------|------------------+
              | HTTPS + Bearer                ^ MQTTS with a
              v                               | per-device identity
       Onomondo REST API                      |
              |                               |
              v                               |
       Onomondo eIM                           |
              ^                               |
              | ESipa HTTPS/ASN.1             |
              |                               |
       IPAe inside the eUICC                  |
              |                               |
       physical SIM/eUICC in SIMCom A7670E ───+
              ^
              | UART / AT
              |
       laptop or future MCU agent
```

The diagram shows two independent paths. MQTT commands and telemetry travel
between the device agent and our VPS through the modem's packet-data connection.
The backend creates SGP.32 orders through the Onomondo REST API; the IPAe inside
the eUICC retrieves them separately from the Onomondo eIM over ESipa. The
backend neither forwards SGP.32 packages through MQTT nor exposes arbitrary
APDU control.

### 2.1 VPS backend

Docker Compose deploys the management API, asynchronous order worker,
PostgreSQL state and audit storage, TLS-enabled Mosquitto, public HTTPS through
Caddy, and a separate migration container.

The backend:

- stores the organization-wide API key in a server-side secret file;
- never returns the key or activation codes in HTTPS/MQTT responses;
- creates orders, records `resourceId`, and polls `new → work → done`;
- validates `outcome` instead of treating `done` as success;
- serializes state-changing operations per EID;
- uses idempotency and correlation identifiers;
- retains local history beyond upstream order retention;
- separates the Onomondo transport adapter from policy;
- rejects arbitrary upstream JSON supplied by an IoT device.

### 2.2 MQTT boundary

MQTT uses TLS on port `8883`. The backend and every IoT device have separate
credentials and topic ACLs; devices cannot access each other's topics.

The validated message model includes retained presence, modem diagnostics,
command IDs, TTL and deduplication, normalized network telemetry, typed requests
covering the documented Onomondo API, and asynchronous normalized SGP.32
results. MQTT QoS 1 provides at-least-once publisher-to-broker delivery;
command-ID deduplication makes duplicates safe.

The Onomondo key is never sent over MQTT, and MQTT is not an ESipa transport.
Having an MQTT command schema does not itself authorize execution: the backend
applies authorization and safety policy to every operation.

### 2.3 IoT device agent and modem

The reference agent runs on a laptop and controls a SIMCom A7670E over USB-UART.
It provides single-owner serial transport, an AT engine with separate URC
handling, an A7670E diagnostics adapter, modem-native SIMCom MQTT/TLS behind a
transport abstraction, an allowlisted dispatcher, persistent deduplication, and
redaction of IMSI, IMEI, and other sensitive identifiers.

The logic is separated from Python/VPS details for later MCU portability. An MCU
implementation must preserve the MQTT schema, unique device credentials,
allowlist, TTL, command-ID journal, and TLS validation, but not the Onomondo key.

## 3. Validation scope and levels

### 3.1 Deployed infrastructure

Validated on the Docker Compose VPS deployment:

- all service startup and health checks, including `health/live` and
  `health/ready`;
- administrator authentication, PostgreSQL migrations and persistence;
- polling recovery after worker restart, idempotency, deduplication, correlation
  identifiers, and audit history;
- Mosquitto TLS, per-device credentials/topic ACLs, closed plaintext port
  `1883`, and exposed MQTTS port `8883` only;
- management API → worker → MQTTS command → device result;
- presence, modem diagnostics, and normalized network telemetry.

### 3.2 Operations executed on a physical eUICC

Validated through the backend, Onomondo eIM, physical eUICC, and SIMCom modem:

- eUICC inventory synchronization;
- `listProfileInfo`, `getRAT`, `listEim`, and EDR;
- order creation, `new → work → done`, and outcome validation;
- additional-profile download using activation codes;
- enable, SIM REFRESH, LTE registration, packet data, and device reconnect;
- switching between the bootstrap and additional profiles;
- automatic rollback when a new profile could not reach the eIM;
- disable and delete of an additional profile while preserving recovery;
- repeated download using a reusable activation code;
- facility lists/lookups, `/rest`, active `/work`, and safe deletion of a
  completed order record without deleting a profile.

This proves the end-to-end path: our interface accepts a command, the backend
creates and tracks the Onomondo order, IPAe executes it on the eUICC, and the
backend validates the outcome against modem telemetry.

### 3.3 Onomondo API coverage

The backend implements typed requests and policy for the documented surface:
eIM information, eUICC inventory, `download`, `psmo`, `eco`, `edr`, `euicc`,
create/list/lookup/delete, `/rest`, `/work`, polling, outcome validation,
rate-limit handling, and local audit retention.

During validation, low-level HTTP clients captured the exact upstream contracts
used by the same typed backend adapter. Those clients and raw responses remain
in the private engineering repository. The key remains on the VPS; devices use
authorized typed MQTT commands and receive no raw management access.

Full API coverage does not mean every irreversible mutation was physically
executed. eIM trust changes, manual eUICC master-data changes, auto-enable,
fallback, and deletion of the last eIM or profile were validated at schema,
validation, and policy level only. They require explicit administrator approval
and a recovery runbook.

## 4. Validated Onomondo API surface

This section summarizes the upstream contracts exercised during validation.
Raw requests and responses remain in the private engineering record.

### 4.1 eIM

`GET /eim` returned the eIM identity/version, ESipa configuration, configuration
artifacts, certificates, root-CI metadata, and initial configuration data. It
does not require an online eUICC, but contains sensitive provisioning artifacts.

### 4.2 eUICC inventory

`GET /euicc` returned five organization eUICCs, their EIDs and eIM master
metadata, counters, association tokens, signature metadata, pagination, and
validation/authentication errors.

### 4.3 Download

Validated real order creation, `new → work → done`, installation success,
list/lookup, reuse after delete/unbind, no partial profile after failure, and
independent confirmation with `listProfileInfo`. Activation codes are read from
an ignored mode-`0600` file and excluded from tracked evidence.

### 4.4 PSMO

Physically validated profile listing and filters, `tagList`, raw/normalized
results, `getRAT`, `enable` with rollback, autonomous rollback, switching among
four profiles, deletion of a disabled disposable profile, redownload,
concurrent read-only PSMOs, per-EID mutation serialization, and order
list/lookup/delete.

We did not disable the last active profile or execute production mutations for
`configureAutoEnable`, fallback attributes, or `setDefaultDpAddress`.

### 4.5 eIM Configuration Operations (eCO)

An eUICC keeps a list of **eIM servers that are trusted to manage it remotely**.
The eCO API reads or changes that trust list. We successfully used `listEim` to
ask the physical card which eIMs are configured, and validated the corresponding
order list and lookup endpoints.

We deliberately did not execute `addEim`, `updateEim`, or `deleteEim`. These
operations change the card's management trust rather than its mobile-network
profile. Deleting or misconfiguring the current eIM can make further remote
management impossible. Onomondo confirmed that the API does not prevent deletion
of the last eIM; recovery would then require device-side initial eIM provisioning.

### 4.6 eUICC Data Request (EDR)

EDR is a **read-only request for technical data stored by the eUICC**. The caller
supplies a `tagList`: a compact list of BER-TLV field identifiers that specifies
which data objects to return. It is comparable to selecting fields in a query;
the tags do not contain commands or new values to write to the card.

We sent a real EDR through the eIM to the physical eUICC, received and decoded
the terminal result, and tested valid, invalid, and edge-case tag selections.
Depending on the requested tags, a response can include eUICC information,
certificates, default provisioning-server addresses, IPA capabilities, device
information, or identifiers. EDR does not change a profile, but its output can
still contain sensitive or opaque ASN.1 data and must therefore be redacted in
logs and user-facing responses.

### 4.7 eUICC configuration

Validated facility list/lookup. `POST /orders/euicc` has no read-only form and
changes eIM-local master data without card interaction. We did not change
`counterValue`, `associationToken`, `signAlgo`, `signPubKey`, or
`consumerEuicc`; invalid values may break later signed-package verification.

### 4.8 Operational views

Validated `/rest`, `/work`, keyset pagination, `absent`, retention behavior,
completed-order deletion, facility lists/lookups, HTTP 401/403/400 cases, and
rate-safe polling at intervals of at least 15 seconds.

## 5. Physical profile test result

Three additional profiles were installed alongside the bootstrap profile,
proving storage of at least four profiles—not the eUICC's claimed maximum.
Each additional profile was enabled separately. After SIM REFRESH, the modem
reported the new ICCID, registered on LTE, established packet data, and restored
DNS/Internet. The card was then returned to the bootstrap profile.

After their subscriptions were activated in the Onomondo Connectivity
Management Platform (CMP), all three profiles worked with packet data. Before
that activation, test-profile enable attempts could not restore eIM connectivity,
so IPAe automatically returned to the prior profile with `enableResult: ok` and
`rollbackResult: ok`.

### 5.1 Representative evidence

Raw modem traces and repeated polling responses are kept out of this overview.
The table below links each claim to a sanitized execution record containing the
test boundary, terminal outcomes, and final observed state.

| Validation | Representative observation | Detailed record |
| --- | --- | --- |
| Profile installation and capacity lower bound | Three downloads returned `profileInstallationResult.finalResult=successResult`; `listProfileInfo` then reported four installed profiles | [Profile lifecycle evidence](../evidence/PROFILE_LIFECYCLE.md) |
| Autonomous recovery | A representative enable operation returned both `enableResult=ok` and `rollbackResult=ok`; the baseline profile was enabled again | [Connectivity and rollback evidence](../evidence/CONNECTIVITY_AND_ROLLBACK.md) |
| Working connectivity on additional profiles | Each profile returned `enableResult=ok`; the modem reported roaming LTE registration, packet attachment, an active PDP context, and successful DNS | [Connectivity and rollback evidence](../evidence/CONNECTIVITY_AND_ROLLBACK.md) |
| Safe cleanup and final state | A disabled disposable profile returned `deleteResult=ok`; the same activation code was reusable, and the final inventory preserved the enabled baseline | [Profile lifecycle evidence](../evidence/PROFILE_LIFECYCLE.md) |

Representative sanitized execution snapshot:

```text
profile download       successResult
profile enable         enableResult=ok
LTE registration       registered_roaming
packet attachment      true
PDP context            active
MQTTS reconnect         succeeded
baseline restore       enableResult=ok
test profile delete    deleteResult=ok
final baseline state   enabled
```

EIDs, ICCIDs, IMSIs, IMEIs, activation codes, certificates, and opaque diagnostic
payloads are omitted or masked in this summary. The linked records retain only
the minimum sanitized evidence required to reproduce and audit the conclusions.
Full raw execution logs are retained in the private engineering repository and
can be provided for authorized review.

## 6. MQTT management model

The MQTT schema covers the complete eUICC management function set. An authorized
device submits a typed MQTTS command, or an administrator creates the equivalent
operation through HTTPS. Permission depends on identity, role, and policy. The
API key stays on the VPS and arbitrary upstream JSON/APDUs are rejected.

The backend supports inventory, EDR, PSMO, download, eCO, eUICC configuration,
and operation status with separate schemas, policies, and normalized results.

```text
1. Authenticate the MQTT device or HTTPS administrator and authorize the EID.
2. Validate profile state, recovery prerequisites, and risk.
3. Acquire the per-EID mutation lock.
4. Read the API key from the server-side secret.
5. Create an order through the typed adapter.
6. Persist resourceId and poll with backoff/Retry-After.
7. Validate the concrete outcome code.
8. Store audit and normalized result.
9. Return no key, activation code, certificates, or privileged raw payload.
10. Correlate ICCID, registration, operator, attachment, PDP address, and
    application connectivity telemetry.
```

### 6.1 Active-profile switching

`enable` arrives through the current profile. SIM REFRESH ends the old packet
session and temporarily disconnects MQTT. The new profile either registers and
reconnects, or cannot reach the eIM and IPAe rolls back to the previous profile.
Backend order state and audit history survive the disconnect. `enableResult: ok`
proves the eUICC state change; application success additionally requires MQTT,
DNS, and the target service to recover.

### 6.2 Backend safety policy

Before creating an order, policy rejects deletion of an enabled, last, or sole
recovery profile; disabling the only enabled profile without recovery; parallel
mutations per EID; blind retry after an ambiguous POST; and arbitrary upstream
JSON/APDUs. Download accepts only typed `activationCode`, which is validated,
redacted from logs/audit, and never returned. Trust-changing operations require
privileged policy, explicit confirmation, a baseline, and a recovery plan.

## 7. Observed Onomondo and SGP.32 beta behavior

### 7.1 Transport and conformance

Onomondo is working toward full SGP.32 v1.2/SGP.33-3 compliance. HTTPS and ASN.1
are available; CoAP and JSON bindings are planned.

### 7.2 Activation codes and download

Codes can be reused after delete/unbind. SM-DP+ blocks duplicates; the eUICC
rejects an installed ICCID, and failed installation leaves no partial profile.
After ambiguity, run `listProfileInfo` before retrying. The eIM does not enforce
a retry count; Onomondo recommended stopping automation after 100 attempts.

### 7.3 Rollback

IPAe, not eIM, owns rollback. It triggers when the enable result cannot reach
the eIM. The observed Kigen IPAe timeout was about 10–12 minutes. Rollback cannot
help without a usable prior profile and does not trigger when eIM is reachable
but unrelated application traffic fails.

### 7.4 Profile policy rules

`getRAT` reports rules the eUICC can accept, not radio technologies or current
profile policy. PPR1 prevents disable, PPR2 prevents delete, and `EEEEEE` means
any mobile operator. Current Onomondo profiles carry neither PPR1 nor PPR2.

### 7.5 Fallback and auto-enable

`fallbackAttribute` is currently visible only in raw `debuginfo`; REST
normalization omits it. Missing `fallbackAllowed` makes a profile ineligible,
and current test profiles do not support fallback. `configureAutoEnable.smdpOid`
has a known encoding bug and must not be sent. Automatic enable has no rollback
guarantee.

### 7.6 Destructive operations

The eIM is a relay and does not prevent disabling/deleting the last profile.
`deleteEim` can remove the last eIM; `lastEimDeleted` reports rather than blocks
that event. Losing every eIM requires local `AddInitialEim`. Our policy must
block these hazards rather than relying on upstream protection.

### 7.7 Concurrency, cancellation, and retention

Orders are handed out oldest-first per EID, but Onomondo has no complete
cross-connection EID lock. Our backend serializes mutations. Duplicates can
occur and normally fail or reapply the same change. `noshowOrder` means no
polling IPA collected the order; its current timeout is about 48 hours and may
change. DELETE removes only the order record: it safely cancels `new`, but is
unsafe during `work` because the mutation can complete while its result is
lost. Completed orders were retained for about seven days when reported;
therefore local audit retention is required.

### 7.8 Connectivity Management Platform

An installed and enabled profile still needs an active CMP subscription.

```text
Before CMP activation: enable ok → registration denied → rollback ok
After CMP activation:  enable ok → LTE + packet data → no rollback
```

## 8. Final status

Confirmed:

- physical eUICC/IPAe execution of SGP.32 orders;
- correct A7670E handling of SIM REFRESH and profile switching;
- working download, enable, rollback, delete, and activation-code reuse;
- all three disposable profiles working after CMP activation;
- storage of at least four profiles on one eUICC;
- working backend/VPS/MQTTS security architecture;
- no need for an Onomondo organization key on the IoT device;
- complete documented API and contract coverage, with irreversible or
  trust-changing mutations blocked or gated by elevated authorization,
  confirmation, and a recovery plan.

Production-hardening work:

- preserve strict destructive-operation guards;
- bind profile switching to application-connectivity checks;
- retain per-EID locking, audit, idempotency, and reconciliation under load;
- extend regression coverage for every backend/MQTT operation;
- port the laptop agent to an MCU without moving privileged credentials.
