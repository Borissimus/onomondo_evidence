# Sanitized Profile Lifecycle Evidence

## Purpose

Verify profile installation, state transition, recovery, deletion, and
activation-code reuse on a physical Onomondo eUICC without risking the baseline
connectivity profile.

## Test boundary

- Physical Onomondo eUICC in a SIMCom A7670E modem.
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
- The backend safety policy preserved a recovery profile and rejected unsafe
  lifecycle requests before creating an upstream order.

All card, subscription, infrastructure, and order identifiers are omitted from
this public record.
