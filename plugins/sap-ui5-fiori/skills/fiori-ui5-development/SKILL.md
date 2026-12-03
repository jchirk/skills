---
name: fiori-ui5-development
description: >-
  Use for SAPUI5 Freestyle views and bindings, Fiori Elements floorplans and annotations, OData UI issues, upgrade review, and local UI tests.
---

# fiori-ui5-development


1. Inspect the manifest for data sources, SAPUI5 minimum version, model type and routing. Confirm whether the app is Freestyle or Fiori Elements and identify the OData version and metadata.
2. For a binding problem, trace model name, scope, context and path in the actual view or fragment. For Fiori Elements, inspect the annotations, entity set and supported extension APIs before adding custom UI. Verify API availability against [the UI5 SDK](https://ui5.sap.com/).
3. Validate with the project's existing UI5 build and lint scripts. Exercise the interaction with QUnit for isolated logic and OPA5 or the project's browser tests for user flows. Use sanitized network evidence for request errors.
4. For upgrade issues compare runtime and declared minimum version, verify deprecation status and use a supported replacement. Include an accessibility check for changed controls.
