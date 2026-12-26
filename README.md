# Awesome browser agents

A curated guide to browser agents, MCP tools, automation frameworks and evaluation environments.

Maintained by [BrowserPair](https://browserpair.com/). BrowserPair is included with an explicit affiliation; third-party projects are independent and their inclusion is not an endorsement or a security audit. Entries are grouped by purpose, not ranked.

## Contents

- [Agent frameworks and interfaces](#agent-frameworks-and-interfaces)
- [Automation foundations](#automation-foundations)
- [Evaluation and benchmarks](#evaluation-and-benchmarks)
- [Choosing an approach](#choosing-an-approach)
- [BrowserPair in context](#browserpair-in-context)
- [Contributing](#contributing)

## Agent frameworks and interfaces

| Project | What it offers | Why explore it |
| --- | --- | --- |
| [Browser Use](https://github.com/browser-use/browser-use) | Open-source Python browser agent and browser-control tooling | Explore model-driven workflows with a local browser or its hosted browser infrastructure |
| [Stagehand](https://github.com/browserbase/stagehand) | SDK for browser interaction and structured extraction | Combine model-guided and programmatic browser workflows, including persistent sessions |
| [Playwright MCP](https://github.com/microsoft/playwright-mcp) | Playwright browser tools exposed through MCP | Give an MCP client structured accessibility-based browser interaction |
| [agent-browser](https://github.com/vercel-labs/agent-browser) | Browser automation CLI for AI agents | Control a browser through shell commands and compact page snapshots |
| [BrowserPair](https://github.com/BrowserPair/browserpair) — maintained by this organization | Connects an AI agent to a user's paired Chrome profile through MCP or REST; also supports managed tasks with a configured Agent Model | Work in the browser profile already in use with durable tasks, bounded authority and outcome verification; application source is private |

These projects can support different local, remote or existing-session configurations. Consult their current documentation; do not infer supported modes from the category alone.

## Automation foundations

| Project | What it offers | Why explore it |
| --- | --- | --- |
| [Playwright](https://github.com/microsoft/playwright) | Browser automation and end-to-end testing | Build repeatable tests, isolate browser contexts and inspect traces across Chromium, Firefox and WebKit |
| [Playwright CLI](https://github.com/microsoft/playwright-cli) | Command-line interface for common Playwright actions | Use shell-based browser actions and agent skills alongside code and tests |

Agentic browser execution and deterministic test automation are related but different tasks. Model choice, retries, authentication, session ownership and outcome checks still need explicit design.

## Evaluation and benchmarks

| Project | What it offers | Why explore it |
| --- | --- | --- |
| [BrowserGym](https://github.com/ServiceNow/BrowserGym) | Gym-style environments and integrations for browser-task evaluation | Run agents against repeatable task environments |
| [WebArena](https://github.com/web-arena-x/webarena) | Canonical benchmark implementation of a realistic web environment for autonomous-agent research | Reproduce benchmark results; its maintainers recommend AgentLab for broader experiments |
| [AgentLab](https://github.com/ServiceNow/AgentLab) | Experiment framework for developing and evaluating web agents | Run reproducible experiments with BrowserGym and its benchmark integrations |

A benchmark result does not guarantee reliability on a live production site. Account state, task ambiguity, dynamic UI, permissions and external effects can change the outcome.

## Choosing an approach

Ask these questions before choosing a tool:

1. **Who owns the session?** A disposable browser context, a managed remote browser or the user's existing profile?
2. **What is the execution interface?** SDK, CLI, MCP or REST?
3. **How is authority bounded?** Websites, capabilities, credentials and user approvals need explicit boundaries.
4. **How is success verified?** Prefer observable state changes over “the click returned successfully.”
5. **What happens after uncertainty?** A timeout is not proof that an external action failed.
6. **Where does data go?** Inspect page observations, model providers, logs and retention.
7. **How will it be evaluated?** Use repeatable tasks plus real-world checks relevant to your workflow.

## BrowserPair in context

BrowserPair pairs with a Chrome profile you already use. Choose a [connected AI app](https://docs.browserpair.com/connect-ai-app) or a [managed task](https://docs.browserpair.com/managed-tasks) with your configured Agent Model. Connected clients provide their own planning; managed tasks use the configured Agent Model. The [Remote MCP](https://docs.browserpair.com/remote-mcp) and [REST API](https://docs.browserpair.com/rest-api) guides describe the integration contracts. The available MCP tools depend on the connection type.

BrowserPair has two fixed, account-wide modes: **Standard** requests confirmation for sensitive operations; **Developer** adds no mode-based confirmations. Neither removes required task confirmations, browser ownership checks, Chrome site access restrictions or safe recovery after uncertain effects. Neither mode imposes a BrowserPair website allowlist or mode-specific capability list. File upload and download are separate account settings, enabled by default in both modes. See [Permissions](https://docs.browserpair.com/permissions), [Developer mode](https://docs.browserpair.com/developer-mode) and [Task semantics](https://docs.browserpair.com/task-semantics).

Tasks normally run in dedicated Chrome tabs in the background. Keep the paired browser online; a site may require human approval, site access or manual input. Optional [Skills](https://docs.browserpair.com/skills-guide) describe reusable workflows but grant no additional browser authority. External MCP and REST observations do not disclose protected categories, even in Developer mode. Review [Sensitive access](https://docs.browserpair.com/sensitive-access) and [Browser sessions and data flow](https://docs.browserpair.com/browser-session-data-flow) before working with private accounts.

[Current pricing](https://browserpair.com/pricing/) · [Official integration recipes](https://github.com/BrowserPair/browserpair-integrations) · [Compare approaches](https://docs.browserpair.com/compare-browser-automation)

## Contributing

Suggest a resource through an Issue or pull request. Include:

- the canonical first-party repository or documentation;
- a short factual description and a specific reason to include it;
- the appropriate category;
- any affiliation with the project;
- evidence for claims beyond the project's basic purpose.

We prefer maintained projects with usable documentation and a distinct role. No paid placement, affiliate links, copied marketing claims or star-count rankings. Keep descriptions neutral and avoid unsupported comparisons.

## Maintenance

Source review refreshed 26 December 2026 against first-party GitHub repositories and public documentation. Repository availability and descriptions were checked; this is not hands-on testing or a comparative performance or security audit. Features, licenses and costs can change; consult each project's current terms.

Broken links, stale descriptions and discontinued tools should be reported through Issues.

[BrowserPair organization](https://github.com/BrowserPair) · [Documentation](https://docs.browserpair.com/) · [Examples](https://github.com/BrowserPair/examples) · [Skills](https://github.com/BrowserPair/skills)
