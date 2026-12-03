---
name: abap-development
description: >-
  Use for ABAP code and DDIC changes, ABAP SQL, transactions, integrations, testing and modernization in ECC, S/4HANA or ABAP Cloud.
---

# abap-development


1. Determine the ABAP language version and system release, then inspect the package, existing conventions, DDIC objects and callers. Check syntax against the target release using [ABAP Cheat Sheets](https://github.com/SAP-samples/abap-cheat-sheets) as examples.
2. Select SQL fields explicitly, guard empty input when using FOR ALL ENTRIES, and verify keys and cardinality before joins. Measure performance with representative data and a trace where available.
3. For write paths, identify the LUW owner, locking, authorization and rollback behavior. Preserve transaction boundaries when adding a BAPI, RFC or enhancement. Inspect the released contract before proposing an exit or standard API. Request explicit confirmation for writes or transport operations.
4. Use [Clean ABAP](https://github.com/SAP/styleguides/blob/main/clean-abap/CleanABAP.md) and project ATC rules. Cover nominal, error and authorization paths with ABAP Unit or an approved integration test. Label local static checks and target-system activation results separately.
