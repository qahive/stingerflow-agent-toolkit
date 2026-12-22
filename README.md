# Stingerflow Agent Toolkit

A cross-agent plugin toolkit for **Stingerflow** test management and QA workflows. It connects AI coding agents to the **Stingerflow MCP Server** and provides the **`using-stingerflow-mcp`** agent skill for structured test case management, defect reporting, artifact uploads, and test automation synchronization.

Works from a single repository across **Antigravity**, **Claude Code**, and **GitHub Copilot** (CLI & VS Code).

---

## What's Included

| Component       | Name                    | Purpose                                                                                                                                                                                                                       |
| :-------------- | :---------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **MCP Server**  | `stingerflow-mcp`       | Connects your agent to `https://api.stingerflow.com/mcp` to read and manage Stingerflow workspaces, projects, test suites, test cases, components, defects, test runs, and signed upload URLs.                                |
| **Agent Skill** | `using-stingerflow-mcp` | Guides the agent through Stingerflow QA workflows—context setup, defect lifecycle management, evidence uploads, test case syncing, automation status syncing, clickable link formatting, and approval gates before mutations. |

---

## Stingerflow MCP Server (`stingerflow-mcp`)

The toolkit configures the remote Streamable HTTP MCP server (`https://api.stingerflow.com/mcp`) authenticated via a Stingerflow Personal Access Token (`STINGERFLOW_API_TOKEN`).

### Core Capabilities

- **Workspaces & Projects**: Discover accessible workspaces (`listing_workspaces`) and projects (`listing_projects`).
- **Test Cases**: List/search, inspect, create, and update test cases (`listing_test_cases`, `fetching_test_case`, `creating_test_case`, `updating_test_case`).
- **Test Suites & Components**: List, create, and update test suites and functional components (`listing_components`, `creating_component`, `creating_test_suite`, `updating_test_suite`).
- **Defects**: Search, fetch, create, and revise defects including severity, status transitions, assignees, components, and HTML descriptions (`listing_defects`, `fetching_defect`, `creating_defect`, `updating_defect`).
- **Test Runs**: List, create, and update test runs (`listing_test_runs`, `creating_test_run`, `updating_test_run`).
- **Artifact Upload URLs**: Generate time-limited pre-signed Google Cloud Storage `PUT` URLs (`generating_upload_url`) for uploading screenshots, logs, traces, videos, and reports.

---

## Bundled Skill (`using-stingerflow-mcp`)

The [`using-stingerflow-mcp`](skills/using-stingerflow-mcp/SKILL.md) skill automatically activates whenever you ask your agent to work with Stingerflow entities—even if you don't mention "Stingerflow" or "MCP" explicitly (for example: _"log a defect"_, _"sync my test cases"_, or _"mark this automated test as automated"_).

### Key Functions & Workflows

#### 1. Workspace & Project Context Resolution

- Reads default `workspaceId` and `projectId` from `.mcp/stingerflow-config.json` in your project root.
- Automatically guides you through selecting a workspace and project on first use (or when you ask to _"setup"_ or _"switch workspace"_) and saves your selection locally.
- Enforces **strict project scoping** so reads and searches never leak across unrelated projects unless you explicitly ask.

#### 2. Structured Defect Management

Reference: [`references/defect-management.md`](skills/using-stingerflow-mcp/references/defect-management.md) | Template: [`resources/defect-template.md`](skills/using-stingerflow-mcp/resources/defect-template.md)

- **Creating defects**: Reviews and clarifies the defect title (always preserving your original title as an option), asks for the target environment (`Staging`, `Beta`, `Production`), prompts for any missing details (Test Data, Steps to Reproduce, Actual Result, Expected Result), and formats descriptions in clean rich-text HTML.
- **Revising defects**: Inspects the existing defect first, validates status transitions (`open` → `in_progress` → `resolved` → `closed` / `reopen` / `invalid`), and preserves the original description by appending dated revision notes.
- **Severity & metadata hygiene**: Applies a standard severity matrix (`critical`, `high`, `medium`, `low`), matches components strictly (proposing a new component instead of force-fitting), and never auto-generates unrequested tags.

#### 3. Evidence & Artifact Uploads

Reference: [`references/upload-artifacts.md`](skills/using-stingerflow-mcp/references/upload-artifacts.md)

- Prompts for supporting evidence (screenshots, log files, screen recordings) during defect creation or verification updates.
- Generates a pre-signed GCS upload URL via `generating_upload_url`, uploads the file directly via HTTP `PUT` with the matching `Content-Type`, and embeds images inline (`<img>`) or links non-image artifacts (`<a>`) in the defect description.

#### 4. Local-to-Stingerflow Test Case Synchronization

Reference: [`references/sync-test-cases.md`](skills/using-stingerflow-mcp/references/sync-test-cases.md)

- Reads local test case definitions and compares them against remote Stingerflow suites and test cases.
- Categorizes each case into `ADD`, `UPDATE`, `DELETE`, or `SKIP` to prevent duplicate suites or test cases.
- Updates local files with resolved Stingerflow IDs and codes after sync completes.

#### 5. Test Automation Status Synchronization

Reference: [`references/sync-test-automation-status.md`](skills/using-stingerflow-mcp/references/sync-test-automation-status.md)

- Inspects automated test scripts (scenarios, assertions, tags/annotations) and validates a 1-to-1 match with Stingerflow test cases—pausing to ask you if a match is ambiguous.
- Updates `automationStatus` to `"automated"` (`toBeAutomated: false`) and re-queries Stingerflow to verify the final state.

#### 6. Clickable Access Links & Approval Guardrails

Reference: [`references/generate-access-link.md`](skills/using-stingerflow-mcp/references/generate-access-link.md)

- **Direct Links**: Renders referenced projects, test cases, defects, and test runs as clickable Stingerflow URLs in responses, tables, and artifacts.
- **Confirmation Before Mutations**: Before executing any write operation (creating/updating test cases, suites, components, defects, or test runs), the agent generates an **Implementation Plan** and waits for your explicit confirmation.

---

## Quick Start

### 1. Get a Stingerflow API Token

Generate a Personal Access Token at [stingerflow.com/workspace/mcp-integration](https://www.stingerflow.com/workspace/mcp-integration).

### 2. Install & Configure

#### Antigravity

1. Install Antigravity CLI
   Mac

```bash
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

Window using powershell

```bash
irm https://antigravity.google/cli/install.ps1 | iex
```

2. Install the plugin (`agy plugin install https://github.com/qahive/stingerflow-agent-toolkit`).
3. Open **Plugins** in the Antigravity APP, select **Stingerflow Agent Toolkit**, enter your `STINGERFLOW_API_TOKEN`, and toggle it **On**.

#### Claude Code

```bash
export STINGERFLOW_API_TOKEN="your-token-here"
```

```bash
/plugin marketplace add qahive/stingerflow-agent-toolkit
/plugin install stingerflow-agent-toolkit@qahive-stingerflow
```

#### GitHub Copilot (CLI & VS Code)

```bash
export STINGERFLOW_API_TOKEN="your-token-here"
```

```bash
copilot plugin marketplace add qahive/stingerflow-agent-toolkit
copilot plugin install stingerflow-agent-toolkit@qahive-stingerflow
```

---

## Example Prompts

Once installed, try asking your agent:

- _"Setup Stingerflow workspace and project for this repo"_
- _"List open high-severity defects in the current project"_
- _"Log a defect: checkout button stays disabled after applying a valid promo code"_
- _"Update defect `PROJ-D1015` status to resolved with my fix summary"_
- _"Sync local test cases in `docs/test-cases/` with Stingerflow"_
- _"Sync test automation status for `tests/e2e/auth/login.spec.ts`"_

---

## Further Documentation

- **Developer & Authoring Guide**: See [`README-dev.md`](README-dev.md) for repository layout, platform compatibility matrix, local development commands, and guidelines for adding skills or MCP servers.
- **Skill Specification**: [`skills/using-stingerflow-mcp/SKILL.md`](skills/using-stingerflow-mcp/SKILL.md)
