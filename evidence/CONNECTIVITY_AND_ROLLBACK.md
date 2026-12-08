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

`enableResult=ok` proves the eUICC profile transition and successful result
delivery to the eIM. Application connectivity is a separate claim, so it was
validated using modem registration, packet-data, DNS, and MQTTS observations.

No subscriber, device, operator-account, or infrastructure identifiers are
included in this public record.
