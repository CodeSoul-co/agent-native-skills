# CodeSoul Agent Native Skills

[简体中文](README_zh.md)

Two production-oriented Agent Skills for taking a real product from an incomplete idea to a
verified Hypha-based Agent product.

> **Official access:** sign in, verify eligibility, and download the current packages from
> [CodeSoul Skill Garden](https://skills.code-soul.com).

This public repository is the usage guide and release doorway. It intentionally does **not**
contain the private Skill packages, mirror their source, or provide a direct-download bypass.

## The two-Skill delivery path

| Phase | Skill | Input | Verified output |
| --- | --- | --- | --- |
| 1. Define | `agent-native-requirements` | An idea, PRD, existing system, or project context | A decision-complete engineering handoff that a development Agent can implement without returning to the user |
| 2. Build | `hypha-domain-builder` | The approved handoff, or equivalent complete contracts | A complete Agent product developed on the latest official Hypha source, with real tests, repair evidence, environment setup, and startup/operations documentation |

The boundary is deliberate. The requirements Skill prepares documents only; the builder consumes
approved documents and implements the product. Use phase 1 alone when you only need a specification,
or both phases when the target product will run on Hypha.

## Start here

1. Open [CodeSoul Skill Garden](https://skills.code-soul.com).
2. Sign in with GitHub and complete the displayed access checks.
3. Download one or both ZIP packages.
4. Extract the package locally. Do not run a Skill directly from inside the ZIP.
5. Ask the coding Agent working on your real repository to install the extracted Skill.
6. Paste the relevant project prompt below and replace the bracketed text.

The website is the only official download entry. Return there for current releases rather than
keeping a hard-coded archive URL.

## The fastest real-project prompts

### 1. Define a project

```text
Help me install the agent-native-requirements Skill from the ZIP I downloaded, then use it to
define my real project: "[project name / problem]". Ask me direct, scenario-based questions until
the requirements are complete enough for an engineering agent to build without coming back to me.
```

Use this when the idea, PRD, workflow, data contract, risk, quality target, or delivery boundary is
not yet fully specified.

### 2. Build a project on Hypha

```text
Help me install the hypha-domain-builder Skill from the ZIP I downloaded. Read the approved
requirements for "[project name]", then build, test, fix, and document the complete Agent product
strictly on the latest Hypha source.
```

Use this only when the engineering handoff is ready, or when you already have an equivalent,
approved PRD plus architecture, interface, data, operations, security, and test contracts.

## Validate and install an extracted package

Run these commands from the extracted package root:

```bash
./scripts/validate.sh
./scripts/install.sh universal --scope user
```

To keep the Skill inside one project:

```bash
./scripts/install.sh universal --scope project --project-dir /absolute/path/to/project
```

Restart the Agent or begin a new session after installation so it reloads the Skill inventory. The
package README also documents native targets and platform-specific locations for Codex, Claude
Code, Kimi Code, OpenCode, Reasonix, OpenClaw, Hermes, Grok Build, Gemini CLI, GitHub Copilot CLI,
and other compatible Agents.

If your Agent does not support a native Skill directory, ask it to read the extracted `SKILL.md`
and its referenced files before working. Keep the complete package together; copying only
`SKILL.md` can remove required templates, references, and validation scripts.

## What the requirements Skill discovers

The interview is deliberately direct and scenario-based. It closes the information engineering
teams commonly have to rediscover:

- real users, situations, end-to-end journeys, and success evidence;
- application surface: API, CLI, web, mobile, desktop, chatbot, scheduled job, or execution flow;
- exact user/system inputs, outputs, formats, consumers, and failure behavior;
- data sources, databases, data assets, creative assets, permissions, freshness, and ownership;
- target delivery grade and promotion path: prototype, controlled pilot, production, or commercial;
- concurrency, latency, availability, capacity, cost, and stability targets;
- Agent behavior, tools, memory, context, execution, prompt, cache, human approval, and evaluation;
- security, privacy, compliance, observability, operations, migration, rollback, and acceptance;
- unknowns and assumptions that must be closed before implementation.

Choosing a lower grade changes the target rigor, but it does not allow development-critical
questions to be skipped.

## What the Hypha builder delivers

`hypha-domain-builder` is not a framework generator or test scaffold. It requires the coding Agent
to clone or update the official [Hypha](https://github.com/CodeSoul-co/Hypha) repository first and
perform deep secondary development through Hypha's real extension contracts.

Depending on the approved requirements, it implements and verifies:

- DomainPack and business workflows;
- governed tools, MCP integrations, execution, memory/context, prompts/reasoning, caches, and policy;
- product-specific API, CLI, web, app, chatbot, or execution surfaces;
- data and asset adapters, environment contracts, secrets handling, and migrations;
- real provider/integration/end-to-end tests, repair and regression loops;
- clean-start verification, release evidence, startup guide, user guide, operations guide, and
  troubleshooting instructions.

Mocks may support unit tests, but they cannot be used as proof that real integrations or the full
user journey work.

## Picking the right path

- **Only documentation is needed:** use `agent-native-requirements`.
- **A complete Hypha product is needed:** use both Skills in order.
- **Approved equivalent documents already exist:** start with `hypha-domain-builder`; it will block
  rather than invent a material missing contract.
- **The product will not use Hypha:** use the requirements Skill, then hand its framework-neutral
  documents to another implementation workflow.

## Official links

- [Download the Skills](https://skills.code-soul.com)
- [Hypha — Agent-native runtime and framework](https://github.com/CodeSoul-co/Hypha)
- [Plasmod — Agent-native data and evidence substrate](https://github.com/CodeSoul-co/Plasmod)
- [CodeSoul on Hugging Face](https://huggingface.co/CodeSoulco)
- [CodeSoul on GitHub](https://github.com/CodeSoul-co)

## Feedback, contact, and contributions

Found an unclear instruction, an installation issue, a useful real-world scenario, or an idea that
would make either Skill more helpful? We would like to hear it.

- Email CodeSoul at [openex@code-soul.com](mailto:openex@code-soul.com).
- Use this public repository's Issues for public documentation feedback and reproducible usage
  reports.
- Read [CONTRIBUTING.md](CONTRIBUTING.md) before proposing a documentation change.

Please never include passwords, API keys, private project data, customer information, or private
Skill package contents in an issue, pull request, or email.

## Development team and license

Developed and maintained by **[CodeSoul](https://github.com/CodeSoul-co)**.

This repository contains public documentation only. The downloadable Skill packages are
source-available software distributed under the PolyForm Strict License 1.0.0 and are limited to
permitted noncommercial use. The license included in each downloaded package is authoritative.
Public visibility of this guide does not grant permission to copy, redistribute, modify, or
commercially use the private Skill packages.
