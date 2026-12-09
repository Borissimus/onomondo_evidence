# Onomondo SGP.32: System Architecture and Validation Summary

## 1. PoC scope and architectural view

### 1.1 What we set out to prove

We built this PoC to test a specific architectural hypothesis: **SGP.32 profile lifecycle
management can be offered to an IoT fleet without placing the organization-wide
Onomondo credential or unrestricted eSIM control on each device.**

Our view is that eSIM lifecycle management is a privileged backend capability,
not a general device feature. The IoT device provides the cellular bearer,
reports its connectivity state, and accepts only device-scoped, typed commands.
The trusted backend owns authorization, policy, serialization, upstream API
access, result validation, and the audit trail.

We set three practical objectives for the PoC:

1. **Centralize trust and policy.** Keep the Onomondo organization API key on a
   controlled VPS and prevent devices from submitting arbitrary upstream JSON
   or APDU commands.
2. **Separate the two communication planes.** Treat SGP.32/ESipa profile
   management and the device application's MQTTS channel as independent paths,
   even though both use the same modem and mobile packet-data connection.
3. **Preserve control through a profile switch.** Persist operation state on the
   backend, tolerate temporary loss of device connectivity, validate the returned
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
MQTT or business service is reachable. We correlated both views during validation.

### 1.3 Scope boundaries

The PoC includes a deployed VPS backend, authenticated HTTPS and MQTTS,
PostgreSQL state and audit history, a physical Onomondo eUICC, a SIMCom modem,
and a laptop-hosted reference agent designed for later MCU porting. We validated
real profile download, enable, connectivity transition, recovery, rollback, and
deletion of disabled disposable profiles.

The PoC does **not** replace the Onomondo eIM or the IPAe, implement SGP.32 on
the MCU, claim formal GSMA conformance, or claim production-scale performance.
We excluded eIM trust changes and deletion of the last usable profile from
physical testing. Section 6.2 describes the implemented guards and remaining
recovery-policy work.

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

We validated retained presence, modem diagnostics, command IDs, TTL and
deduplication, normalized network telemetry, and
asynchronous normalized SGP.32 operation-status notifications. The application
channel was physically tested through the A7670E native TLS/MQTT stack over
cellular packet data. MQTT QoS 1 provides at-least-once publisher-to-broker
delivery; command-ID deduplication makes duplicates safe.

Our backend accepts SGP.32 orders through the authenticated HTTPS management
API. Submitting SGP.32 orders over MQTT is not currently implemented.

The Onomondo key is never sent over MQTT, and MQTT is not an ESipa transport.
Device-originated SGP.32 requests would need a separate authenticated,
EID-scoped consumer that invokes the same backend validation and policy.

### 2.3 IoT device agent and modem

The reference agent runs on a laptop and controls a SIMCom A7670E over USB-UART.
It provides single-owner serial transport, an AT engine with separate URC
handling, an A7670E diagnostics adapter, modem-native SIMCom MQTT/TLS behind a
transport abstraction, an allowlisted dispatcher, persistent deduplication, and
redaction of IMSI, IMEI, and other sensitive identifiers.

The logic is separated from Python/VPS details for later MCU portability. An MCU
implementation must preserve the MQTT schema, unique device credentials,
allowlist, TTL, command-ID journal, and TLS validation, but not the Onomondo key.

**Evidence:** [Modem-native MQTTS observations](../evidence/MQTT_MODEM_TRANSPORT.md#observations).

## 3. Validation scope and levels

### 3.1 Deployed infrastructure

We validated the following on our Docker Compose VPS deployment:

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

We downloaded profiles and executed lifecycle operations on the physical eUICC
using the SIMCom modem's cellular connection. IPAe received and executed the
SGP.32 work on the card. We then checked the profile inventory and modem state.

We submitted orders through trusted HTTP diagnostic clients and also tested
the management-backend integration. Our validation covered:

- eUICC inventory synchronization;
- `listProfileInfo`, `getRAT`, `listEim`, and EDR;
- order creation, `new → work → done`, and outcome validation;
- additional-profile download using activation codes;
- enable, SIM REFRESH, LTE registration, packet data, and device reconnect;
- switching between the bootstrap and additional profiles;
- automatic rollback when a new profile could not reach the eIM;
- transition of the previous profile to disabled when another was enabled,
  and deletion of a disabled disposable profile while preserving recovery;
- repeated download using a reusable activation code;
- facility lists/lookups, `/rest`, active `/work`, and safe deletion of a
  completed order record without deleting a profile.

We validated both cellular paths: physical SGP.32 profile management and the
device application's modem-native MQTTS channel. We correlated order outcomes
with inventory and modem observations. Our backend evaluates the upstream
outcome; making operation success depend on application-connectivity checks
remains a production-hardening task.

### 3.3 Onomondo API coverage

The backend implements typed requests and policy for the documented surface:
eIM information, eUICC inventory, `download`, `psmo`, `eco`, `edr`, `euicc`,
create/list/lookup/delete, `/rest`, `/work`, polling, outcome validation,
rate-limit handling, and local audit retention.

During validation, low-level HTTP clients captured the exact upstream contracts
used by the same typed backend adapter. Those clients and raw responses remain
in the private engineering repository. The key remains on the VPS; devices use
the diagnostics/status MQTT channel and receive no raw management access.

We implemented request validation for the documented API surface, but excluded
eIM trust changes, manual eUICC master-data changes, auto-enable, fallback, and
deletion of the last eIM or profile from physical tests.
Schema and confirmation checks cover high-risk request types, but they do not
constitute complete recovery validation. Recovery runbooks and stronger guards
remain production-hardening requirements (see Section 6.2).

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

We validated profile download and installation on the physical eUICC over
the modem's cellular connection, including order creation, `new → work → done`,
list/lookup, reuse after deletion/unbinding in the tested sequence, and
independent confirmation with `listProfileInfo`. We have not established how
every download failure affects partial profile state.
Activation codes are read from an ignored mode-`0600` file and excluded from
tracked evidence.

### 4.4 PSMO

We physically validated profile listing and filters, `tagList`, raw/normalized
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

We validated facility list/lookup. `POST /orders/euicc` has no read-only form and
changes eIM-local master data without card interaction. We did not change
`counterValue`, `associationToken`, `signAlgo`, `signPubKey`, or
`consumerEuicc`; invalid values may break later signed-package verification.

### 4.8 Operational views

We validated `/rest`, `/work`, keyset pagination, `absent`, retention behavior,
completed-order deletion, facility lists/lookups, HTTP 401/403/400 cases, and
backend order polling configured at 15-second intervals. Some diagnostic
view checks used shorter intervals. We have not benchmarked upstream rate limits.

## 5. Physical profile test result

We installed three additional profiles alongside the bootstrap profile,
demonstrating storage of at least four profiles. We did not measure maximum
capacity. We enabled each additional profile separately. After SIM REFRESH,
the modem reported the new ICCID, registered on LTE, established packet data, and restored
DNS/Internet. We then returned the card to the bootstrap profile.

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
| Profile installation and capacity lower bound | Three downloads returned `profileInstallationResult.finalResult=successResult`; `listProfileInfo` then reported four installed profiles | [Profile lifecycle evidence](../evidence/PROFILE_LIFECYCLE.md#executed-sequence-and-observations) |
| Autonomous recovery | A representative enable operation returned both `enableResult=ok` and `rollbackResult=ok`; the baseline profile was enabled again | [Recovery scenario](../evidence/CONNECTIVITY_AND_ROLLBACK.md#recovery-scenario) |
| Working connectivity on additional profiles | Each profile returned `enableResult=ok`; the modem reported roaming LTE registration, packet attachment, an active PDP context, and successful DNS | [Successful-connectivity scenario](../evidence/CONNECTIVITY_AND_ROLLBACK.md#successful-connectivity-scenario) |
| Safe cleanup and final state | A disabled disposable profile returned `deleteResult=ok`; the same activation code was reusable, and the final inventory preserved the enabled baseline | [Profile lifecycle conclusions](../evidence/PROFILE_LIFECYCLE.md#conclusions) |

Selected results from our lifecycle and transport tests:

```text
profile download       successResult
profile enable         enableResult=ok
LTE registration       registered_roaming
packet attachment      true
PDP context            active
MQTTS reconnect        succeeded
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

The implemented MQTT channel carries device presence, modem telemetry,
diagnostics requests/results, and backend SGP.32 operation-status notifications.
Administrators submit allowlisted SGP.32 orders through authenticated HTTPS.
We validated profile download and installation on the physical eUICC over
cellular data, alongside MQTTS messaging through the modem itself. Adding
MQTT-based order submission would extend the command interface; the two
cellular transport paths are already validated.

The backend supports inventory, EDR, PSMO, download, eCO, eUICC configuration,
and operation status through its HTTPS interface. The organization API key
stays on the server; devices receive neither the key nor arbitrary APDU access.

```text
1. Authenticate the HTTPS administrator and validate the requested EID.
2. Validate the allowlisted order and require confirmation where applicable.
3. Check recent profile inventory for lifecycle mutations.
4. Create a durable operation under per-EID serialization.
5. Use the server-side credential to submit the order.
6. Persist resourceId and poll with backoff/Retry-After.
7. Validate the concrete upstream outcome and retain local audit history.
8. Publish a normalized operation-status notification to the bound device.
9. Correlate profile inventory and modem/application observations during validation.
```

### 6.1 Active-profile switching

`enable` arrives through the current profile. SIM REFRESH ends the old packet
session and temporarily disconnects MQTT. With rollback requested, our tests
showed both successful reconnection and autonomous restoration of the previous
profile after failed connectivity.
We retain the working baseline as a recovery option.
Backend order state and audit history survive the disconnect. `enableResult: ok`
records the enable result, but must be read together with any `rollbackResult`
and the final inventory. Application success additionally requires MQTT, DNS,
and the target service to recover.

### 6.2 Backend safety policy

The current backend requires recent profile inventory for lifecycle changes,
rejects deletion of an enabled or last profile, and rejects disabling the only
enabled profile. It serializes active operations per EID and does not blindly
repeat an ambiguous POST. The allowlist defaults `enable.rollback` to `true`
when omitted, but accepts an explicit `false`.

State-changing request types require an authenticated administrator and
`confirm=true`. Download activation codes are encrypted in queued operation
storage and redacted from responses and audit output. Arbitrary upstream
operation names and device-side raw APDU commands are not accepted.

We still need to track which disabled profile has verified working connectivity,
enforce a last-eIM count guard, and validate a recovery runbook. Our current
confirmation flag uses the same administrator identity; it does not provide
a separate privileged role or multi-party approval.

## 7. Observed Onomondo and SGP.32 beta behavior

We distinguish the beta integration context we used during the PoC from our
own observations and engineering recommendations. We did not independently
validate the vendor roadmap or formal conformance.

### 7.1 Transport and conformance

The beta integration information available during our PoC described HTTPS and
ASN.1 support, work toward full SGP.32 v1.2/SGP.33-3 compliance, and planned
CoAP and JSON bindings.

Our tests exercised HTTPS API integration and physical eUICC/IPAe execution.
We did not test CoAP, alternative ESipa JSON bindings, or formal conformance.
The backend validates returned outcomes; it does not independently implement
SGP.32 signature verification or establish SGP.33 certification.

### 7.2 Activation codes and download

**Our observation.** We deleted a disabled test profile, confirmed its absence
with `listProfileInfo`, and downloaded it again using the same activation code.
Subsequent installations brought the inventory to four profiles while
preserving the baseline. This demonstrates reuse and a capacity lower bound
in our tested setup; it is not a universal activation-code reuse guarantee.
We did not establish duplicate-rejection and partial-installation behavior
across all download failure scenarios.

**Engineering recommendation.** After an ambiguous submission, reconcile the
existing order and actual profile inventory before authorizing another download.
Do not interpret a temporary absence from inventory as proof that pending work
cannot still complete. Bound polling and retries separately; our tests do not
justify a universal limit of 100 attempts or automatic repeated download POSTs.

**Evidence:** [Installation, deletion, and activation-code reuse](../evidence/PROFILE_LIFECYCLE.md#executed-sequence-and-observations).
This is a sanitized sequence summary, not a complete raw execution log.

### 7.3 Rollback

**Our observation.** We requested rollback before CMP activation and received
both `enableResult=ok` and `rollbackResult=ok`. A subsequent inventory confirmed
that the baseline was enabled again. In one run, we observed
approximately 12 minutes 42 seconds from `work` to `done`; this includes
execution and observation delays and is not a measurement of the IPAe's internal
timeout. After CMP activation, each additional profile established packet data
without a rollback result.

**Engineering recommendation.** Preserve a known-working recovery profile and
request rollback explicitly. A recovery/bootstrap profile is not necessarily
a profile with the SGP.32 `fallbackAttribute`. Check the complete outcome and
final inventory, then independently verify network registration, packet data,
DNS, and MQTTS/application recovery. Treat these as separate success criteria.

IPAe rollback must not be used as an application-health guarantee. Our tests
did not isolate a failure where the eIM remained reachable but MQTT failed.
That case needs its own health monitoring and recovery policy. Use the observed
operation duration to inform deadlines, not as a guaranteed rollback timer.

**Evidence:** [Autonomous recovery](../evidence/CONNECTIVITY_AND_ROLLBACK.md#recovery-scenario) and
[connectivity after CMP activation](../evidence/CONNECTIVITY_AND_ROLLBACK.md#successful-connectivity-scenario).

### 7.4 Profile policy rules

`getRAT` reports rules the eUICC can accept, not radio technologies or current
profile policy. PPR1 prevents disable, PPR2 prevents delete, and `EEEEEE` means
any mobile operator in the beta interpretation recorded for this integration.
Our integration information described the tested Onomondo profiles as carrying
neither PPR1 nor PPR2. We cannot infer that profile-specific property from
`getRAT` alone.

Our physical `getRAT` request returned `ppr1=true`, `ppr2=true`, and
`allowedOperators.mccMnc=EEEEEE`. These are rule-authorization-table values, not
evidence that the active profile is protected from disable/delete. Our successful
lifecycle tests are separate evidence about the disposable profiles. Do not
infer current profile policy or a fleet-wide property from this table alone.

### 7.5 Fallback and auto-enable

`fallbackAttribute` is currently visible only in raw `debuginfo`; REST
normalization omits it. Missing `fallbackAllowed` makes a profile ineligible,
and current test profiles do not support fallback. `configureAutoEnable.smdpOid`
has a known encoding bug and must not be sent. Automatic enable has no rollback
guarantee. We treated these as beta integration constraints; we did not
physically exercise these behaviors.

Our backend rejects `configureAutoEnable.smdpOid`, and the regression suite
covers that rejection. We did not physically configure fallback or auto-enable.
Preserving a working baseline in our tests therefore does not demonstrate
support for either feature.

### 7.6 Destructive operations

The beta integration context warns that upstream acceptance is not a safety
guarantee: removal of the last usable profile or eIM can leave a device without
remote recovery. The described `lastEimDeleted`/local `AddInitialEim` recovery
behavior was not exercised in our PoC. We did not delete the last profile or eIM.

**Our assessment.** For unattended devices, an accepted destructive operation
can still be operationally unsafe. Losing remote access can require physical
intervention, so the management backend must own the safety decision rather
than rely on upstream rejection or a device-side UI check.

**Our observation.** Physical deletion was limited to a disabled disposable
profile while we preserved a working baseline. We describe our implemented
guards and their limits in Section 6.2. Our current confirmation flag does not
provide multi-step authorization or last-eIM protection.

**Engineering recommendation.** Add enforced protection for the last verified
recovery profile and last management relationship, recheck relevant state before
execution, and require a separately authorized maintenance/recovery workflow for
operations that could remove remote access. Client-side checks can improve the
operator experience but must not substitute for backend enforcement.

**Evidence:** [Physical test boundary](../evidence/PROFILE_LIFECYCLE.md#test-boundary) and
[profile lifecycle conclusions](../evidence/PROFILE_LIFECYCLE.md#conclusions). We preserved the baseline throughout these tests.

### 7.7 Concurrency, cancellation, and retention

Our backend serializes operations per EID. Separate diagnostic tests also
completed concurrent read-only upstream PSMOs; they do not establish a universal
upstream scheduling or cross-client locking guarantee.

Deleting one completed read-only order produced `deleted`, followed by `absent`
on lookup and repeated deletion, without changing the profile. We could still
retrieve a completed result after more than 24 hours; we did not measure its final
retention duration. Previously reported seven-day
retention and approximately 48-hour `noshowOrder` limits are integration context,
not durations established by those tests.

**Engineering recommendation.** Retain outcomes locally and avoid deleting
in-flight orders. The backend rejects deletion when its precheck sees `work`,
but a `new` order can be collected between that check and DELETE. This race
means we cannot guarantee cancellation using the precheck alone. We recommend
limiting cleanup to archived terminal orders; deleting a record does not undo
a card-side mutation.

### 7.8 Connectivity Management Platform

An installed and enabled profile still needs an active CMP subscription.

```text
Before CMP activation: enable ok → registration denied → rollback ok
After CMP activation:  enable ok → LTE + packet data → no rollback
```

## 8. Final status

### 8.1 Confirmed capabilities

We confirmed the following in our PoC:

- physical eUICC/IPAe execution of SGP.32 orders and profile downloads over the
  modem's cellular connection;
- correct A7670E handling of SIM REFRESH and profile switching;
- working download, enable, rollback, disabled-profile deletion, and activation-code reuse;
- all three disposable profiles working after CMP activation;
- storage of at least four profiles on one eUICC;
- working backend/VPS integration and a modem-native MQTTS application channel
  over cellular packet data, with per-device authentication and topic ACLs;
- no need for an Onomondo organization key on the IoT device;
- allowlisted HTTP request coverage for the documented API facilities, with
  schema validation, confirmation gates, and the lifecycle guards described
  above. Physical-test boundaries are listed in Sections 3 and 4.

### 8.2 Production-hardening work

- preserve existing guards and add verified-recovery-profile and last-eIM protection;
- add stronger authorization and an enforced recovery/maintenance workflow;
- implement device-originated SGP.32 MQTT requests if required;
- bind profile switching to application-connectivity checks;
- retain per-EID locking, audit, idempotency, and reconciliation under load;
- extend regression coverage for every backend/MQTT operation;
- port the laptop agent to an MCU without moving privileged credentials.
