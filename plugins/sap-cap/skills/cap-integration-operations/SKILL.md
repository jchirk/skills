---
name: cap-integration-operations
description: >-
  Use for CAP remote services, authorization, messaging, multitenancy, SAP HANA troubleshooting and Cloud Foundry readiness.
---

# cap-integration-operations


1. Identify CAP runtime and version, profile, service bindings and execution target. Inspect project configuration and [CAP documentation](https://cap.cloud.sap/docs/) before changing dependencies.
2. For remote services, confirm protocol, imported model, destination name, authentication and tenant propagation with the actual configuration. Test mock and authorized remote cases separately. Keep service keys out of project files and logs.
3. For authorization, test roles and restrictions with expected allow and deny cases, including cross-tenant access where applicable. For messaging, confirm delivery and retry behavior with idempotent handlers.
4. For HANA errors, distinguish model compilation, binding, connectivity, privileges and runtime SQL. Inspect sanitized logs. Use a least-privilege development database account for authorized checks.
5. Before Cloud Foundry deployment, build locally with the project's pinned tools, inspect the deployment descriptors and dependencies, and identify the org, space and services. Obtain explicit confirmation for deployment and schema changes.
