# Sanitized Profile Lifecycle Evidence

## Purpose

Verify profile installation, state transition, recovery, deletion, and
activation-code reuse on a physical Onomondo eUICC without risking the baseline
connectivity profile.

## Test boundary

- Physical Onomondo eUICC in a SIMCom A7670E modem.
- Real profile downloads and SGP.32 execution used the modem's cellular
  connection and the IPAe on the card. Order submission through the trusted
  HTTP client is separate from that card-side transport.
- Orders created and polled by the trusted VPS backend through the documented
  Onomondo API.
- One known-working baseline profile was preserved throughout the test.
- Three disposable test profiles were available for lifecycle validation.
- State-changing operations were serialized per eUICC.

## Executed sequence and observations

| Step | Observable result |
| --- | --- |
| Read initial inventory | Baseline profile reported `enabled` |
| Download test profile | `profileInstallationResult.finalResult=successResult` |
| Read inventory | New profile reported `disabled`; baseline remained `enabled` |
| Enable with rollback requested | eUICC accepted the transition and returned `enableResult=ok` |
| Restore baseline | Baseline returned to `enabled`; test profile became `disabled` |
| Delete disabled test profile | `deleteResult=ok` |
| Verify deletion | Deleted profile was absent from `listProfileInfo` |
| Reuse the same activation code | Download again returned `successResult` |
| Install remaining test profiles | Inventory reported four installed profiles in total |
| Final safety check | Baseline was `enabled`; all disposable profiles were `disabled` |

## Conclusions

- Download, enable, restore, disabled-profile deletion, and redownload worked on
  the physical eUICC.
- The same activation code was reusable after the profile had been deleted and
  unbound.
- The card stored at least four profiles concurrently. This is a demonstrated
  lower bound, not a claim about its maximum capacity.
- The physical test procedure preserved the working baseline profile.
- Separate backend checks reject deletion of an enabled or last profile and
  disabling the only enabled profile. They do not yet track verified recovery
  capability or enforce a last-eIM guard; these are hardening requirements.

All card, subscription, infrastructure, and order identifiers are omitted from
this public record.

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

### Profile A download

Source: `PROFILE_LIFECYCLE_RUN.md`, section “2. First download of Profile A”.

```text
$ onomondo-api/run.sh download create \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --eid <EID_1> \
    --activation-code-file <PROFILE_A_ACTIVATION_CODE_FILE>
{
  "resourceId": "<ORDER_ID_02>",
  "lookup": "/api/orders/download/<ORDER_ID_02>"
}
```

```text
$ onomondo-api/run.sh download lookup \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --resource-id <ORDER_ID_02>
status: new -> work -> done
profileInstallationResult:
  iccid: <PROFILE_A_ICCID>
  finalResult: successResult
```

### Delete the disabled test profile

Source: `PROFILE_LIFECYCLE_RUN.md`, section “6. Delete disabled Profile A”.

```text
$ onomondo-api/run.sh psmo delete-profile \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --eid <EID_1> \
    --iccid <PROFILE_A_ICCID> \
    --confirm-profile-change
{
  "resourceId": "<ORDER_ID_06>",
  "lookup": "/api/orders/psmo/<ORDER_ID_06>"
}
```

```text
$ onomondo-api/run.sh psmo lookup \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --resource-id <ORDER_ID_06>
status: new -> done
outcome:
  - deleteResult: ok
```

### Verify deletion

Source: `PROFILE_LIFECYCLE_RUN.md`, section “7. Confirm Profile A is absent”.

```text
$ onomondo-api/run.sh psmo list-profiles \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --eid <EID_1>
{
  "resourceId": "<ORDER_ID_07>",
  "lookup": "/api/orders/psmo/<ORDER_ID_07>"
}
```

```text
$ onomondo-api/run.sh psmo lookup \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --resource-id <ORDER_ID_07>
status: new -> work -> done
profiles:
  - ICCID <BASELINE_ICCID>, enabled
```

### Reuse the Profile A activation code

Source: `PROFILE_LIFECYCLE_RUN.md`, section “8. Reuse the same activation code”.

```text
$ onomondo-api/run.sh download create \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --eid <EID_1> \
    --activation-code-file <PROFILE_A_ACTIVATION_CODE_FILE>
{
  "resourceId": "<ORDER_ID_08>",
  "lookup": "/api/orders/download/<ORDER_ID_08>"
}
```

```text
$ onomondo-api/run.sh download lookup \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --resource-id <ORDER_ID_08>
status: new -> work -> done
profileInstallationResult:
  iccid: <PROFILE_A_ICCID>
  finalResult: successResult
```

```text
$ onomondo-api/run.sh psmo list-profiles \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --eid <EID_1>
{
  "resourceId": "<ORDER_ID_09>",
  "lookup": "/api/orders/psmo/<ORDER_ID_09>"
}
```

```text
$ onomondo-api/run.sh psmo lookup \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --resource-id <ORDER_ID_09>
status: new -> done
profiles:
  - ICCID <PROFILE_A_ICCID>, disabled
  - ICCID <BASELINE_ICCID>, enabled
```

### Install Profiles B and C

Source: `PROFILE_LIFECYCLE_RUN.md`, section “9. Install Profiles B and C for the capacity lower bound”.

```text
$ onomondo-api/run.sh download create \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --eid <EID_1> \
    --activation-code-file <PROFILE_B_ACTIVATION_CODE_FILE>
{
  "resourceId": "<ORDER_ID_10>",
  "lookup": "/api/orders/download/<ORDER_ID_10>"
}
```

```text
$ onomondo-api/run.sh download lookup \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --resource-id <ORDER_ID_10>
status: new -> work -> done
profileInstallationResult:
  iccid: <PROFILE_B_ICCID>
  finalResult: successResult
```

```text
$ onomondo-api/run.sh download create \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --eid <EID_1> \
    --activation-code-file <PROFILE_C_ACTIVATION_CODE_FILE>
{
  "resourceId": "<ORDER_ID_11>",
  "lookup": "/api/orders/download/<ORDER_ID_11>"
}
```

```text
$ onomondo-api/run.sh download lookup \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --resource-id <ORDER_ID_11>
status: new -> work -> done
profileInstallationResult:
  iccid: <PROFILE_C_ICCID>
  finalResult: successResult
```

### Verify four profiles and the enabled baseline

Source: `PROFILE_LIFECYCLE_RUN.md`, section “10. Final inventory and modem state”.

```text
$ onomondo-api/run.sh psmo list-profiles \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --eid <EID_1>
{
  "resourceId": "<ORDER_ID_12>",
  "lookup": "/api/orders/psmo/<ORDER_ID_12>"
}
```

```text
$ onomondo-api/run.sh psmo lookup \
    --base-url <ONOMONDO_API_BASE_URL> \
    --api-key-file <API_KEY_FILE> \
    --resource-id <ORDER_ID_12>
status: new -> done
profiles:
  - ICCID <PROFILE_A_ICCID>, disabled, ISD-P <PROFILE_A_ISDP_AID>
  - ICCID <BASELINE_ICCID>, enabled,  ISD-P <BASELINE_ISDP_AID>
  - ICCID <PROFILE_B_ICCID>, disabled, ISD-P <PROFILE_B_ISDP_AID>
  - ICCID <PROFILE_C_ICCID>, disabled, ISD-P <PROFILE_C_ISDP_AID>
```

```text
Active ICCID: <BASELINE_ICCID>
EPS registration: roaming (CEREG 0,5)
Packet attached: yes
PDP context 1: active, IPv4 assigned
DNS resolution for <DNS_TEST_HOST>: successful
```
