# Onomondo SGP.32: System Architecture & Validation Summary

## 1. PoC scope and architectural view

### 1.1 What we set out to prove

We built this PoC to validate Onomondo’s SGP.32 API and determine whether an IoT fleet can manage
SGP.32 profiles without exposing organization-wide Onomondo keys or granting unrestricted eSIM
control to individual devices.

Our approach was to:

- Keep credentials, authorization, safety checks, and audit history on the backend.
- Separate SGP.32 profile management from application MQTTS traffic, while using the same cellular connection.
- Keep operation state through profile switches and verify that both profile management and application connectivity recover.

### 1.2 PoC overview

![Onomondo SGP.32 PoC architecture](architecture.png)

The blue path carries device commands, telemetry, and results over MQTTS. The green path carries
SGP.32 work: our backend creates an Onomondo order, and IPAe on the eUICC retrieves and executes it
through the eIM.

### 1.3 Scope boundaries

The PoC includes a deployed VPS backend, HTTPS and MQTTS, PostgreSQL, a physical Onomondo eUICC, a
SIMCom modem, and a laptop-hosted agent intended for later MCU porting.

We tested real downloads, profile switches, connectivity recovery, rollback, and deletion of
disabled test profiles. We did not implement an eIM or IPAe, certify GSMA conformance, or test
production scale. We excluded eIM trust changes and deletion of the last usable profile from
physical tests. Section 6.2 describes the remaining safety work.

### 1.4 Terminology

- IoT device: a macOS laptop running our Python agent, connected by FTDI USB-UART to a SIMCom A7670E with a physical eUICC. An MCU is the intended future host.
- Administrator: a person or system using the authenticated management API.
- Backend: our VPS service that holds the Onomondo key, checks requests, and tracks orders.
- Mobile network operator: the MNO/MVNO providing cellular service, not a system administrator.

## 2. Implemented Architecture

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

Our system has two cellular paths: device agent ↔ VPS over MQTTS, and eUICC IPAe ↔ Onomondo eIM over
ESipa. The backend creates orders through the Onomondo REST API. It does not tunnel SGP.32 through
MQTT or expose raw APDU control.

### 2.1 VPS Backend

Docker Compose runs the API, order worker, PostgreSQL, TLS Mosquitto, Caddy HTTPS proxy, and a
migration container.

The backend keeps the API key in a server-side secret file, validates allowed requests, serializes
operations per EID, and records `resourceId`, correlation IDs, and audit history. It polls new →
work → done and checks the outcome; done alone is not success. Idempotency prevents duplicate
submissions when the same request is retried with the same idempotency key. Local history survives
upstream record cleanup. Keys and activation codes are excluded from API/MQTT responses.

### 2.2 MQTT Boundary

MQTT uses TLS on port 8883, separate backend/device credentials, and per-device topic ACLs. We
tested presence, diagnostics, telemetry, operation-status notifications, command expiry, and
persistent deduplication through the modem’s native TLS/MQTT stack. QoS 1 provides at-least-once
publisher-to-broker delivery; command IDs handle duplicates.

SGP.32 orders are submitted through authenticated HTTPS. Adding device-originated order requests
requires an EID-scoped MQTT handler using the same backend checks. The Onomondo key never goes to
the device or broker.

### 2.3 IoT Device Agent and Modem

The laptop agent controls the A7670E over one shared UART owner. It separates AT replies from
unsolicited events, gathers diagnostics, uses modem-native TLS/MQTT, accepts only allowed commands,
and masks sensitive identifiers.

An MCU port must preserve the message schema, device identity, allowed commands, expiry checks,
persistent command-ID journal, and TLS validation. It must not receive the Onomondo key.

## 3. Validation Scope and Levels

### 3.1 Deployed Infrastructure

We implemented:

- VPS service startup, live/ready health checks, administrator authentication, migrations, and persistence.
- Worker restart recovery, idempotency, deduplication, correlation, and audit history.
- Broker TLS and device ACLs: port 8883 exposed, plaintext 1883 closed.
- API → worker → MQTTS → device → result, plus presence and telemetry.

### 3.2 Operations Executed on a Physical eUICC

We downloaded profiles and ran lifecycle operations on the physical eUICC over the modem’s cellular
connection. IPAe executed the work. We checked inventory and modem state using trusted HTTP
diagnostic clients and backend integration tests.

We validated:

- eUICC inventory, `listProfileInfo`, `getRAT`, `listEim`, and EDR.
- Order creation, new → work → done, and outcome checks.
- Downloads, switching among four profiles, SIM REFRESH, LTE registration, packet data, and reconnection.
- Autonomous rollback, the previous profile becoming disabled after a switch, and deletion of a disabled test profile while preserving the baseline.
- Activation-code reuse, facility lists/lookups, /rest, /work, and completed-order deletion without changing a profile.

Both SGP.32 and modem-native MQTTS worked over cellular data. We correlated order results with modem
observations during testing. Making backend success depend on application-health checks remains
future work.

### 3.3 Onomondo API Coverage

Our backend supports validated requests for eIM information, eUICC inventory, download, PSMO, eCO,
EDR, eUICC configuration, order views/cleanup, polling, rate-limit handling, and audit retention.

We did not physically test eIM trust changes, manual eUICC master-data changes, auto-enable,
fallback, or deletion of the last eIM/profile. Onomondo warned that some of these operations could
remove connectivity or remote management, and reported bugs and unresolved fallback behavior. These
tests remain deferred until we have a verified recovery procedure and the relevant beta limitations
are clarified. Request validation and confirmation gates do not replace recovery checks and
runbooks.

## 4. Validated Onomondo API Surface

Our private engineering records contain the diagnostic commands and condensed responses used to
validate these API contracts.

### 4.1 eIM

GET /eim returned identity/version, ESipa settings, configuration artifacts, certificates, root-CI
metadata, and initial configuration data. It works without an online eUICC, but its provisioning
data is sensitive.

### 4.2 eUICC Inventory

GET /euicc returned five organization eUICCs with EIDs, counters, association tokens, signature
metadata, and pagination. We also tested validation and authentication errors.

### 4.3 Download

We tested physical downloads, order states, list/lookup, reuse after deletion/unbinding, and
independent inventory checks. We have not established partial-profile behavior for every download
failure. Activation codes came from ignored mode-0600 files and were excluded from public evidence.

### 4.4 PSMO

We tested profile listing/filtering, `tagList`, raw/normalized results, `getRAT`, enable with
rollback, autonomous recovery, four-profile switching, disabled-profile deletion, redownload,
concurrent read-only PSMOs, per-EID serialization, and order list/lookup/delete.

We did not disable the last active profile or physically change `configureAutoEnable`, fallback
attributes, or `setDefaultDpAddress`.

### 4.5 eIM Configuration Operations (eCO)

eCO reads or changes the eUICC’s trusted eIM list. We tested `listEim` and order list/lookup, but
did not execute `addEim`, `updateEim`, or `deleteEim`.

Wrong trust settings can remove remote management. Onomondo told us that the last eIM can be deleted
and recovery would require device-side initial provisioning; we did not test that destructive case.

### 4.6 eUICC Data Request (EDR)

EDR reads eUICC data selected by BER-TLV identifiers in `tagList`. These tags select fields, not
commands. We tested real EDR execution and valid, invalid, and edge-case selectors.

Responses can contain card/IPA information, certificates, provisioning addresses, identifiers, and
opaque ASN.1. They require redaction even though EDR does not change a profile.

### 4.7 eUICC Configuration

We tested facility list/lookup. POST /orders/euicc changes eIM-local master data without card
interaction and has no read-only form. We did not change `counterValue`, `associationToken`,
`signAlgo`, `signPubKey`, or `consumerEuicc`; invalid values can break later signed-package
verification.

Onomondo advised that manual `counterValue`/`associationToken` changes are normally unnecessary
unless eIM configuration changes. The reply did not give a complete recovery procedure or answer the
`signAlgo`/`signPubKey` ownership questions. We keep these changes outside physical validation.

### 4.8 Operational Views

We tested /rest, /work, keyset pagination, absent handling, retention observations, completed-order
deletion, facility views, and HTTP 401/403/400 cases. Backend order polling uses 15-second
intervals; some diagnostic views used shorter intervals. We did not benchmark upstream rate limits.

## 5. Physical Profile Test Result

We installed three test profiles alongside the baseline: at least four profiles fit on the card. We
did not measure maximum capacity.

After CMP subscription activation, each test profile enabled, changed the modem’s ICCID, registered
on LTE, attached packet data, and restored DNS/connectivity. We then restored the baseline. Before
activation, a failed registration caused autonomous recovery with `enableResult=ok` and
`rollbackResult=ok`.

### 5.1 Representative evidence

The links below contain scenario descriptions and excerpts from actual execution records.
Identifiers and secret-file paths use consistent placeholders; repeated polling is condensed. These
are not complete raw terminal captures.

| Validation | Representative observation | Detailed record |
| --- | --- | --- |
| Profile installation and capacity lower bound | Three downloads returned `profileInstallationResult.finalResult=successResult`; `listProfileInfo` then reported four installed profiles | [Profile lifecycle evidence](../evidence/PROFILE_LIFECYCLE.md#executed-sequence-and-observations) |
| Autonomous recovery | A representative enable operation returned both `enableResult=ok` and `rollbackResult=ok`; the baseline profile was enabled again | [Recovery scenario](../evidence/CONNECTIVITY_AND_ROLLBACK.md#recovery-scenario) |
| Working connectivity on additional profiles | Each profile returned `enableResult=ok`; the modem reported roaming LTE registration, packet attachment, an active PDP context, and successful DNS | [Successful-connectivity scenario](../evidence/CONNECTIVITY_AND_ROLLBACK.md#successful-connectivity-scenario) |
| Safe cleanup and final state | A disabled disposable profile returned `deleteResult=ok`; the same activation code was reusable, and the final inventory preserved the enabled baseline | [Profile lifecycle conclusions](../evidence/PROFILE_LIFECYCLE.md#conclusions) |

We omit or mask EIDs, ICCIDs, IMSIs, IMEIs, activation codes, certificates, and opaque payloads.
Separate runs remain separate in the [public evidence repository](https://github.com/Borissimus/onomondo_evidence).

## 6. Management Model

Administrators initiate SGP.32 operations through our backend’s HTTPS API. The backend validates
requests, creates orders through the Onomondo API, and tracks their outcomes. MQTT carries
diagnostics, presence, telemetry, and operation status.

The management workflow covers request validation, order execution, status reporting, and
connectivity verification:

1. Authenticate the administrator and validate the EID.
2. Validate the allowed order and required confirmation.
3. Check recent inventory for lifecycle changes.
4. Create a durable operation under per-EID serialization.
5. Submit with the server-side credential.
6. Store `resourceId` and poll with backoff/`Retry-After`.
7. Validate the outcome and retain audit history.
8. Publish normalized status to the bound device.
9. Correlate inventory and application connectivity during validation.

### 6.1 Active-Profile Switching

Profile switching can interrupt cellular connectivity and the MQTT session. With rollback requested,
we observed successful cellular connectivity on the new profiles after CMP activation and
restoration of the baseline after failed connectivity before activation. Backend operation state and
audit history persist independently of the device connection.

Read `enableResult` together with `rollbackResult` and final inventory. Application success also
requires DNS, MQTT, and the target service to recover.

### 6.2 Backend Safety Policy

Our backend requires recent profile inventory for enable, disable, and delete operations. It blocks
deletion of an enabled or last profile, blocks disabling the only enabled profile, and serializes
active operations per EID. It does not blindly repeat an ambiguous POST. Our backend defaults
`enable.rollback` to true but accepts explicit false; the Onomondo API documents a default of false.

State-changing orders require administrator authentication and `confirm=true`. Queued activation
codes are encrypted and redacted from responses/audit. Arbitrary upstream operation names and
device-side APDUs are rejected.

We still need verified recovery-profile tracking, last-eIM protection, and an enforced recovery
workflow. Confirmation uses the same administrator identity; it is not a separate privileged role or
multi-party approval.

## 7. Observed Onomondo and SGP.32 Beta Behavior

### 7.1 Activation Codes and Download

**Our experience.** We deleted a disabled profile, confirmed its absence with `listProfileInfo`, and
downloaded it again using the same activation code. We needed Onomondo’s clarification to understand
reuse conditions and how to retry after an interrupted or ambiguous download.

**Recommendation.** Extend the existing workflow with a recovery example showing how to reconcile
order status with profile inventory before resubmitting. Cover a lost POST response, reuse after
deletion and EID unbinding, and how the previously advised 100-attempt limit should be applied.

**Evidence:** [Activation-code reuse](../evidence/PROFILE_LIFECYCLE.md#executed-sequence-and-observations).

### 7.2 Rollback

**Our experience.** Before CMP activation, `enableResult=ok` plus `rollbackResult=ok` was followed
by an enabled baseline in inventory. One run took about 13 minutes from observed work to done,
including execution and polling delays; this is not the internal IPAe timer. After CMP activation,
all three profiles connected without a rollback result.

**Recommendation.** Extend the documented rollback parameter and result with an example
distinguishing successful switching from recovery to the previous profile. Explain the trigger
conditions, timing settings for the supplied IPAe, and why application-only connectivity failures do
not trigger rollback. Explain the consequences of `rollback=false` in the existing switching example
and show when to request `rollback=true`.

**Evidence:** [Recovery](../evidence/CONNECTIVITY_AND_ROLLBACK.md#recovery-scenario) and [post-CMP connectivity](../evidence/CONNECTIVITY_AND_ROLLBACK.md#successful-connectivity-scenario).

### 7.3 Profile Policy Rules

**Our experience.** We initially interpreted `ppr1=true` and `ppr2=true` from `getRAT` as
restrictions on the installed profile. Onomondo clarified that these describe rules the eUICC can
accept, not the profile’s active policy, and that `EEEEEE` means any operator.

**Recommendation.** Clarify the authorization-table context in `GetRatPsmo` and `RatEntry`, with an
annotated response explaining the `EEEEEE` wildcard. Explain how clients can determine an installed
profile’s active policy before attempting a state change.

### 7.4 Fallback and Auto-Enable

**Our experience.** We needed direct clarification to understand fallback eligibility, how to
identify the fallback profile, and the result returned by `configureAutoEnable`. Onomondo reported
that fallback information was available only in `debuginfo`, the supplied profiles lacked fallback
permission, and `smdpOid` had an encoding bug. The Kigen fallback trigger was still being
investigated.

We blocked `smdpOid` in our backend and deferred physical fallback and auto-enable tests. These
limitations left us without a validated recovery scenario for those features.

**Recommendation.** Document how clients should read fallback status and eligibility, preferably
through normalized REST fields. Resolve the difference between `configureAutoEnableResult` in the
OpenAPI schema and `configureImmediateEnableResult` in the written reply. Confirm the current status
of the `smdpOid` issue and the supplied IPAe’s fallback trigger, and document auto-enable recovery
limitations.

### 7.5 Destructive Operations

**Our experience.** We safely deleted a disabled test profile while preserving the working baseline.
Onomondo confirmed that the eIM does not protect the last profile or eIM configuration. We deferred
those destructive tests because we did not have a verified recovery procedure for the supplied
cards.

**Recommendation.** Add explicit consequences and required client checks to the existing disable,
delete, and `deleteEim` documentation. Explain that `lastEimDeleted` reports deletion rather than
preventing it. Extend the existing initial eIM configuration information with a tested device-side
`AddInitialEim` recovery example for the supplied cards.

**Evidence:** [Test boundary](../evidence/PROFILE_LIFECYCLE.md#test-boundary) and [lifecycle conclusions](../evidence/PROFILE_LIFECYCLE.md#conclusions).

### 7.6 Concurrency, Cancellation, and Retention

**Our experience.** Concurrent read-only PSMOs completed successfully in our diagnostic tests.
Deleting an archived completed order returned deleted, followed by absent, without changing the
profile. Another completed result remained available after more than 24 hours; we did not measure
its full retention period. Following Onomondo’s clarification, we serialize backend operations per
EID and retain results locally.

**Recommendation.** Explain ordering guarantees between separate orders for the same EID, including
across facilities and connections. Define DELETE behavior in new and work states and enforce safe
cancellation server-side, since the state can change after a client checks it. Reconcile the
documented absence of automatic cleanup for completed orders with the earlier written reply
describing seven-day retention.

### 7.7 Connectivity Management Platform

An installed, enabled profile also needs an active CMP subscription.

- Before CMP activation: enable ok → registration denied → rollback ok.
- After CMP activation: enable ok → LTE and packet data → no rollback.

**Recommendation.** Add CMP subscription activation to the test-profile setup checklist and link it
from the download and enable workflow. Explain that profile installation, profile enablement, and
subscription activation are separate checks, and show how to verify readiness before switching.

### 7.8 Conclusions and Feedback

We validated the core profile lifecycle through the Onomondo API and physical eUICC, alongside a
separate modem-native MQTTS application channel. The main integration challenge was understanding
failure and recovery behavior well enough to automate operations safely.

Onomondo’s direct answers helped resolve important questions. The most useful additions would be
practical recovery examples, explicit cancellation behavior for each order state, and a versioned
list of known issues and workarounds. The documented cleanup policy should also be reconciled with
the earlier written retention guidance. Test-profile setup should explicitly include CMP
subscription activation: in our tests, the additional profiles only gained connectivity after this
step.

These improvements would reduce integration effort and help clients build safer automation.

## 8. Final Status

### 8.1 Confirmed Capabilities

We confirmed:

- Physical SGP.32 downloads, enable, rollback, disabled-profile deletion, and code reuse over cellular data.
- SIM REFRESH handling, all three test profiles working after CMP activation, and at least four stored profiles.
- VPS integration and modem-native MQTTS with device authentication and topic ACLs, without the Onomondo key on the device.
- Validated HTTP request support and confirmation/lifecycle guards for the documented API surface, within the physical-test limits above.

### 8.2 Production-Hardening Work

Next steps:

- Add verified recovery-profile tracking, last-eIM protection, stronger authorization, and an enforced recovery workflow.
- Add device-originated MQTT order requests if needed.
- Tie profile-switch success to application-health checks.
- Test locking, audit, idempotency, and reconciliation under load; expand backend/MQTT regression coverage.
- Port the agent to an MCU without moving privileged credentials.
- Confirm the remaining IPAe fallback and configuration-recovery questions, and recheck version-specific API limits before enabling those features.
