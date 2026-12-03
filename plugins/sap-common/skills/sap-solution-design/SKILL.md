---
name: sap-solution-design
description: >-
  Use for SAP documentation research, release compatibility, standard-first analysis and Clean Core architecture decisions.
---

# sap-solution-design


1. Identify product, edition, release and language/runtime version. Record the system and project evidence supplied by the user. Mark unknown values explicitly.
2. Start with the process requirement and look for a standard feature or released API in [SAP Help](https://help.sap.com/) and [SAP Business Accelerator Hub](https://api.sap.com/). Use SAP Docs when configured, with generic queries only. Verify relevant source excerpts and version scope before relying on them.
3. Compare standard configuration, key-user extensibility, on-stack developer extensibility and side-by-side BTP. Assess lifecycle, data ownership, authorization, latency and upgrade impact. For RAP versus CAP, identify which runtime owns transactions and verify the integration contract.
4. Identify the released extension point or API and its release contract. Document gaps, assumptions and any exception with its owner and upgrade risk.
5. Deliver a short decision record with evidence, selected option, validation steps and unresolved compatibility questions. Keep client data and credentials in approved systems.
