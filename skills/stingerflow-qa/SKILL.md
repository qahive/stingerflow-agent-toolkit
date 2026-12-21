---
name: stingerflow-qa
description: Manage Stingerflow test suites, test cases, test runs, components, and defects across QA workflows. Use whenever the user asks to organize test cases, execute or track test runs, or report and sync defects in Stingerflow.
---

# Stingerflow QA Workflow

Use this skill when working with Stingerflow test management resources through the configured Stingerflow MCP tools.

## Core Workflow

1. **Discover context first**:
   - List available projects to identify the target project ID.
   - List components or test suites under the project before creating or updating items so names and hierarchy stay consistent.
2. **Authoring test cases**:
   - Group related scenarios into the appropriate test suite and component.
   - Include clear preconditions, step-by-step actions, and expected results.
3. **Running tests & tracking defects**:
   - Create or update a test run for the target test cases.
   - When a test fails, create a defect linked to the relevant project/component with clear reproduction steps, expected behavior, and actual behavior.
   - Sync defects to Azure DevOps only when the user explicitly requests syncing.

## Guardrails

- Confirm destructive or bulk updates before executing them.
- Never fabricate project, suite, test case, or defect IDs — always query them first.
