# Sanitized Connectivity and Rollback Evidence

## Purpose

Verify that profile switching affects the real cellular bearer as expected and
that the eUICC can recover when a newly enabled profile cannot reach the eIM.

## Recovery scenario

Before the disposable subscriptions were enabled in the Connectivity Management
Platform, a test-profile transition could not establish the required eIM
connectivity. The operation completed with:

```text
enableResult=ok
rollbackResult=ok
```

The eUICC autonomously restored the previous working profile. A subsequent
inventory request confirmed the baseline profile as `enabled` and the test
profile as `disabled`.

In one recorded run, the interval from observed `work` to `done` was approximately
12 minutes 42 seconds. This is an operation-observation interval, including
execution and polling delays, not an isolated measurement of the IPAe rollback
timer. The raw timeline remains in the private engineering record.

## Successful-connectivity scenario

After the disposable subscriptions were activated, each of the three test
profiles was enabled separately with rollback requested. For every profile:

- the SGP.32 outcome contained `enableResult=ok` without a rollback result;
- SIM REFRESH changed the active ICCID observed by the modem;
- the modem registered on a roaming LTE network;
- packet attachment and the PDP context became active;
- an IP address was assigned;
- DNS resolution and Internet connectivity succeeded;
- the device application channel could reconnect through the new profile.

The baseline profile was restored after the tests and independently confirmed
as enabled.

## Interpretation

`enableResult=ok` alone does not establish the final active profile: the
recovery test also returned `rollbackResult=ok`. Read the full outcome and
confirm the final inventory. Application connectivity is a separate claim,
validated using modem registration, packet-data, DNS, and MQTTS observations.
The recorded runs do not isolate the case where the eIM remains reachable but
the application service is unreachable.

No subscriber, device, operator-account, or infrastructure identifiers are
included in this public record.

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

The rollback run and post-CMP retest are separate runs, presented separately below.

### Pre-CMP activation: enable and autonomous rollback

Source: `PROFILE_LIFECYCLE_RUN.md`, section “4. Enable Profile A with rollback”.

```text
$ onomondo-api/run.sh psmo enable \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --eid <EID_1> \
    --iccid <PROFILE_A_ICCID> \
    --rollback true \
    --confirm-profile-change
{
  "resourceId": "<ORDER_ID_04>",
  "lookup": "/api/orders/psmo/<ORDER_ID_04>"
}
```

```text
Profile A became active: ICCID <PROFILE_A_ICCID>
Network registration was rejected: CEREG 0,3
Packet attachment was lost: CGATT 0
IPAe later restored the baseline ICCID <BASELINE_ICCID> autonomously
Baseline network registration recovered: CEREG 0,5; CGATT 1
```

```text
$ onomondo-api/run.sh psmo lookup \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --resource-id <ORDER_ID_04>
status: new -> work -> done
outcome:
  - enableResult: ok
  - rollbackResult: ok
```

### Confirm the restored baseline

Source: `PROFILE_LIFECYCLE_RUN.md`, section “5. Verify rollback result”.

```text
$ onomondo-api/run.sh psmo list-profiles \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --eid <EID_1>
{
  "resourceId": "<ORDER_ID_05>",
  "lookup": "/api/orders/psmo/<ORDER_ID_05>"
}
```

```text
$ onomondo-api/run.sh psmo lookup \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --resource-id <ORDER_ID_05>
status: new -> done
profiles:
  - ICCID <PROFILE_A_ICCID>, disabled
  - ICCID <BASELINE_ICCID>, enabled
```

### Post-CMP activation: Profile A

Source: `CMP_ACTIVATION_RETEST.md`, section “Profile A”.

```text
$ onomondo-api/run.sh psmo enable \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --eid <EID_1> \
    --iccid <PROFILE_A_ICCID> \
    --rollback true \
    --confirm-profile-change
{
  "resourceId": "<ORDER_ID_13>",
  "lookup": "/api/orders/psmo/<ORDER_ID_13>"
}
```

```text
ICCID: <PROFILE_A_ICCID>
EPS registration: roaming
Operator: <VISITED_PLMN_1>
Radio: LTE
Packet attached: yes
PDP IPv4: assigned
```

```text
$ onomondo-api/run.sh psmo lookup \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --resource-id <ORDER_ID_13>
status: new -> work -> done
outcome:
  - enableResult: ok
```

### Post-CMP activation: Profile B

Source: `CMP_ACTIVATION_RETEST.md`, section “Profile B”.

```text
$ onomondo-api/run.sh psmo enable \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --eid <EID_1> \
    --iccid <PROFILE_B_ICCID> \
    --rollback true \
    --confirm-profile-change
{
  "resourceId": "<ORDER_ID_14>",
  "lookup": "/api/orders/psmo/<ORDER_ID_14>"
}
```

```text
ICCID: <PROFILE_B_ICCID>
Initial state: short network search with NO SERVICE
Final EPS registration: roaming
Operator: <VISITED_PLMN_1>
Radio: LTE
Packet attached: yes
PDP IPv4: assigned
DNS for <DNS_TEST_HOST>: successful
```

```text
$ onomondo-api/run.sh psmo lookup \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --resource-id <ORDER_ID_14>
status: new -> work -> done
outcome:
  - enableResult: ok
```

### Post-CMP activation: Profile C

Source: `CMP_ACTIVATION_RETEST.md`, section “Profile C”.

```text
$ onomondo-api/run.sh psmo enable \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --eid <EID_1> \
    --iccid <PROFILE_C_ICCID> \
    --rollback true \
    --confirm-profile-change
{
  "resourceId": "<ORDER_ID_15>",
  "lookup": "/api/orders/psmo/<ORDER_ID_15>"
}
```

```text
ICCID: <PROFILE_C_ICCID>
Initial state: short network search with NO SERVICE
Final EPS registration: roaming
Operator: <VISITED_PLMN_2>
Radio: LTE
Packet attached: yes
PDP IPv4: assigned
DNS for <DNS_TEST_HOST>: successful
```

```text
$ onomondo-api/run.sh psmo lookup \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --resource-id <ORDER_ID_15>
status: new -> work -> done
outcome:
  - enableResult: ok
```

### Post-CMP activation: Restore baseline profile

Source: `CMP_ACTIVATION_RETEST.md`, section “Restore baseline profile”.

```text
$ onomondo-api/run.sh psmo enable \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --eid <EID_1> \
    --iccid <BASELINE_ICCID> \
    --rollback true \
    --confirm-profile-change
{
  "resourceId": "<ORDER_ID_16>",
  "lookup": "/api/orders/psmo/<ORDER_ID_16>"
}
```

```text
$ onomondo-api/run.sh psmo lookup \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --resource-id <ORDER_ID_16>
status: new -> work -> done
outcome:
  - enableResult: ok
```

```text
ICCID: <BASELINE_ICCID>
EPS registration: roaming
Operator: <VISITED_PLMN_2>
Radio: LTE
Packet attached: yes
PDP IPv4: assigned
```

### Post-CMP activation: Final profile inventory

Source: `CMP_ACTIVATION_RETEST.md`, section “Final profile inventory”.

```text
$ onomondo-api/run.sh psmo list-profiles \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --eid <EID_1>
{
  "resourceId": "<ORDER_ID_17>",
  "lookup": "/api/orders/psmo/<ORDER_ID_17>"
}
```

```text
$ onomondo-api/run.sh psmo lookup \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --resource-id <ORDER_ID_17>
status: new -> done
profiles:
  - ICCID <PROFILE_A_ICCID>, disabled
  - ICCID <BASELINE_ICCID>, enabled
  - ICCID <PROFILE_B_ICCID>, disabled
  - ICCID <PROFILE_C_ICCID>, disabled
```

The excerpt for Profile A contains no DNS output; none has been added.
MQTTS transport results are recorded separately in
[Modem-native MQTTS evidence](MQTT_MODEM_TRANSPORT.md#sanitized-excerpts-from-actual-test-runs).
