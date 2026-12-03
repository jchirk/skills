---
name: abap-service-development
description: >-
  Use for ABAP CDS and DCL, RAP behavior and service bindings, and classic Gateway or OData service extensions.
---

# abap-service-development


1. Inspect the existing CDS model, metadata, service registration and protocol version. Identify whether the implementation uses RAP or classic Gateway and verify release and released dependencies.
2. For RAP, trace root and child entities, composition cardinality, behavior definitions, actions and service exposure. Establish managed versus unmanaged and draft behavior before changing save or validation logic.
3. For classic Gateway, locate the actual service model and runtime extensions before choosing a supported enhancement. Confirm field names, keys, navigation, deep payloads and batch semantics in metadata and a sanitized request.
4. Verify read/write authorization separately. CDS access controls alone do not authorize a modification. Test successful and denied requests, validation errors and rollback or draft behavior in an approved test system.
5. Refer to [SAP RAP samples](https://github.com/SAP-samples/abap-platform-rap-opensap) and [SAP Help](https://help.sap.com/) for the target release.
