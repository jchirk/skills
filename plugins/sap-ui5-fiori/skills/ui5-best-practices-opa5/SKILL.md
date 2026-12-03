---
name: ui5-best-practices-opa5
description: This skill should be used in any OPA5 task - creating, modifying, extending, debugging, fixing or reviewing an integration test. Use when the user asks to "write an OPA5 test", "add an OPA5 journey", "fix the OPA5 test failure" or mentions OPA5 or its components - opaTest, page object, journey, waitFor.
---

<!-- SPDX-FileCopyrightText: 2026 SAP SE or an SAP affiliate company and UI5 plugins for coding agents contributors -->
<!-- SPDX-License-Identifier: Apache-2.0 -->

# OPA5 Guidelines and Tools

## Handle Special Cases (follow when planning and writing an OPA5 test)
- **Initial Configuration for OPA5 Test** → follow `references/configuration.md`
- **If the test-case spans multiple views** → follow `references/handle-multiple-views.md`
- **Teardown the App** → follow `references/handle-teardown.md`

## Set Up Browser Inspection Tools (follow **before running the OPA5 test**)
**Purpose:** Efficient inspection of test failures with minimal steps.
**Prerequisites:** A tool to load the OPA5 test in the browser and evaluate javascript in the browser window (e.g. MCP Playwright)
**Instructions:** → follow `references/setup-inspection-tools.md`

## Provenance

Imported from [UI5/plugins-coding-agents](https://github.com/UI5/plugins-coding-agents/blob/77fece677395b4a1a2ec901f91a426ba6783211a/plugins/ui5/skills/ui5-best-practices-opa5/SKILL.md) at commit `77fece677395b4a1a2ec901f91a426ba6783211a`. Licensed under Apache-2.0.
