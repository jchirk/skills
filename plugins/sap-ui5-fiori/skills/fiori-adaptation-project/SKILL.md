---
name: fiori-adaptation-project
description: >-
  Use to investigate or change a SAPUI5 Adaptation Project, app variant, Flex change, controller extension, or custom field and OData payload in a standard Fiori app.
---

# fiori-adaptation-project


1. Identify the original application ID and version, target SAPUI5 release, the app variant descriptor (`manifest.appdescr_variant` if present), Flex layer and current change files. Separate the source app from the variant and inspect the original source or an authorized preview.
2. Trace the concrete control and stable selector, the view/controller, the binding context, and the actual model name. Confirm which model and extension APIs are public for this release. Record evidence or request the missing artifact before proposing an identifier.
3. Prefer a supported Flex change. For an extension, verify the documented controller lifecycle and extension point before choosing a fragment, custom field or dynamic visibility rule. Read [Adaptation Projects](references/adaptation.md) for payload and validation steps.
4. Show the planned change and how it can be rolled back. Preview and validate with existing project tools. Obtain confirmation for deployment.
