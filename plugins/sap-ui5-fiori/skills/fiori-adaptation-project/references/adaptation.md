# Evidence and validation

- Inspect the baseline route, URL parameters, visible UI and saved values before changing the variant. Reuse an existing public extension where possible. Record the affected selectors and the Flex layer the project actually uses.
- In an approved test session, inspect a sanitized network request and the service's `$metadata`. Determine OData V2 or V4, the entity set and writable fields, and whether POST uses a root entity, a navigation property, or a batch change set.
- For a custom property or deep insert, first confirm the backend service exposes and accepts it. Match types and navigation cardinalities to metadata. Use a documented extension or binding path and avoid intercepting private requests.
- Verify rendering, keyboard interaction, navigation, successful save, rejected save, reload and persistence. Compare the sanitized request before and after the change. Recheck selectors and public APIs after a UI5 or app upgrade.
- Use [SAP Fiori tools documentation](https://help.sap.com/docs/SAP_FIORI_tools) and [SAPUI5 documentation](https://ui5.sap.com/) for the actual target versions.
