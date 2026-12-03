---
name: sap-troubleshooting
description: >-
  Use to investigate SAP incidents, integration failures, version mismatches, and authorization errors across ABAP, UI5, CAP and BTP.
---

# sap-troubleshooting


1. Record release, component, environment, failing action, expected result and timestamps with timezone. Redact tokens, user identifiers and business data.
2. Reproduce in a safe environment and inspect the first failing layer using existing logs or authorized traces. Correlate request IDs across layers before changing configuration. For access errors, identify the principal, requested resource and failing enforcement layer.
3. Form a hypothesis and identify a check that distinguishes it from competing causes. Confirm the smallest change in development and repeat the failing action with a regression case.
4. Report observations, confidence, changes and checks still requiring system access. Obtain explicit confirmation before a sensitive operation. Keep production read-only.
