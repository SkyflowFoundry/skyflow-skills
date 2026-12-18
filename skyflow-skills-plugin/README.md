# Skyflow Skills

Guided Skyflow workflows for AI agents. This plugin packages **skills** — structured documentation, sample schemas, and API examples that an agent can reference when helping you implement Skyflow features. Each skill follows the [Agent Skills](https://agentskills.io/specification) format.

This plugin contains skills only. It does **not** connect to any MCP server and requires **no environment variables**. In Claude Code you can pair it with the `skyflow-developer-mcp` plugin from the [Skyflow MCP marketplace](https://github.com/SkyflowFoundry/claude) for live API access.

Part of the [Skyflow Skills repo](../README.md).

## Install

### Claude Code

Add the Skyflow Skills marketplace:

```sh
/plugin marketplace add SkyflowFoundry/skyflow-skills
```

Install the plugin:

```sh
/plugin install skyflow-skills@skyflow-skills-marketplace
```

### Cursor and Grok Bot

Open **Settings → Plugins**, paste `https://github.com/SkyflowFoundry/skyflow-skills` into the **Search or Paste Link** box, then select **skyflow-skills** and click **Add**.

### Other agents

Hosts that support [Agent Plugins](https://agent-plugins.org/specification) can load this directory directly through its root `plugin.json`. For hosts that only support Agent Skills, see the standalone downloads in the [repo README](../README.md#standalone-skill-downloads).

## Skills

Skills are guided workflows that help an agent assist you with common Skyflow tasks. They provide structured documentation, sample schemas, and API examples that the agent can reference when helping you implement Skyflow features.

The agent invokes the relevant skill automatically when it fits what you're working on. Claude Code also exposes each skill as a slash command in the form `/skyflow-skills:<skill-name>`.

| Skill | Claude Code slash command |
| ----- | ------------------------- |
| Get Started with Skyflow | `/skyflow-skills:get-started` |
| Inventory Sensitive Data | `/skyflow-skills:inventory-sensitive-data` |
| Plan Skyflow Implementation | `/skyflow-skills:plan-skyflow-implementation` |
| Create Vault | `/skyflow-skills:create-vault` |
| Create Flow Vault | `/skyflow-skills:create-flow-vault` |
| De-identify Sensitive Data | `/skyflow-skills:deidentify-sensitive-data` |
| Run Pipelines | `/skyflow-skills:run-pipelines` |
| Call REST APIs | `/skyflow-skills:call-rest-apis` |
| Migrate SDK V1 to V2 | `/skyflow-skills:migrate-sdk-v1-to-v2` |
| Quickstart: Node.js | `/skyflow-skills:quickstart-node` |
| Quickstart: JS Browser (Elements) | `/skyflow-skills:quickstart-js-browser` |

### Get Started with Skyflow

**Claude Code slash command:** `/skyflow-skills:get-started`

The **get-started** skill is the front door for a new Skyflow integration or POC. It orients new users and agents, then hands off to the right skill. It walks through four quick decisions — checking whether you have an account and whether it's a trial, sandbox, or production account (which drives the base URLs and how carefully to handle data), getting an API bearer token into your environment securely (never into the chat or logs), clarifying your goal (explore, plan, POC, or production-ready), and picking a working mode (educational/collaborative or get-it-done) — then routes you to the appropriate skill, API, SDK, and docs. Supporting references cover the account-type/base-URL matrix and secure credential setup.

### Inventory Sensitive Data

**Claude Code slash command:** `/skyflow-skills:inventory-sensitive-data`

The **inventory-sensitive-data** skill finds the sensitive data in a codebase, schema, or AI pipeline and shows where it goes. It needs no Skyflow account. The agent reads schemas, models, API contracts, and forms to list PII, PHI, payment, financial, and secret fields. It then traces each field to the places it ends up, such as logs, analytics, error trackers, caches, third-party APIs, LLM prompts, embeddings, and vector stores. Each flow gets a severity and a minimization fix, and the result is a report that never contains the sensitive values themselves. The report also maps onto the data inventory worksheet in **plan-skyflow-implementation** for users who go on to plan a Skyflow integration. References to OWASP LLM risks are linked where they apply.

### Plan Skyflow Implementation

**Claude Code slash command:** `/skyflow-skills:plan-skyflow-implementation`

The **plan-skyflow-implementation** skill guides you through planning a complete Skyflow implementation using the Define-Build-Go Live framework. It helps you assess requirements (data inventory, schema design, environment setup), plan technical integration (authentication, SDK integration, access controls, testing), and prepare for production (security review, data migration, launch). The skill includes use case classification, phase-specific checklists, tokenization decision trees, implementation templates, and security review guidance.

### Create Vault

**Claude Code slash command:** `/skyflow-skills:create-vault`

The **create-vault** skill guides you through creating Skyflow vaults programmatically using the Management API. It covers three approaches: using pre-built templates (Quickstart, Payment, PIIData, CustomerIdentity, Plaid), uploading a custom schema, or starting from scratch. The skill includes complete API examples for listing templates, creating vaults, and updating schemas, along with comprehensive documentation on configuring field tags for tokenization policies, redaction/DLP settings, validation rules, and compliance classifications (GDPR, CCPA, HIPAA, etc.). Sample vault schemas are provided for common use cases like payment processing, customer identity management, and PII storage.

### Create Flow Vault

**Claude Code slash command:** `/skyflow-skills:create-flow-vault`

The **create-flow-vault** skill guides you through designing and creating a Flow Vault, Skyflow's next-generation vault. It covers schema design (tables, unique and composite keys, column data types including JSON and file columns), token group design (deterministic or non-deterministic tokens, format-preserving tokens, right to forget, transient tokens), redactions and hashing, validating a schema with a dry run, setting up policies, roles, and service accounts, and a first insert, read, detokenize, and query round trip. Sample schemas cover customer PII, KYC documents with file columns, and JSON profiles.

### De-identify Sensitive Data

**Claude Code slash command:** `/skyflow-skills:deidentify-sensitive-data`

The **deidentify-sensitive-data** skill walks through protecting sensitive data in text, documents, images, and audio with Skyflow Detect v2. It helps you choose the right pattern (real-time text, individual files, automatic de-identification of vault file columns with triggers, or bulk processing with pipelines), pick entity types using recommended PII, PCI, and PHI groups, choose de-identification types and whether results must be restorable, create a stored Detect configuration, poll asynchronous runs, re-identify, and protect LLM prompts end to end. Supporting references cover entity types and per-format file and media options.

### Run Pipelines

**Claude Code slash command:** `/skyflow-skills:run-pipelines`

The **run-pipelines** skill helps you move large volumes of data into, out of, or through Skyflow with Pipelines. It helps you choose between the Data API, Pipelines, the Detect API, and triggers, pick a pipeline action (import, update, tokenize, detokenize, de-identify, transfer, export), set up S3 or SFTP access and PGP encryption keys, create and run pipelines, monitor runs, and handle report and error files. Recipes cover bulk-loading a CSV into a vault, producing a tokenized copy of a file, detokenizing a file for a partner, and bulk de-identifying a bucket of documents with Detect.

### Call REST APIs

**Claude Code slash command:** `/skyflow-skills:call-rest-apis`

The **call-rest-apis** skill provides expertise on Skyflow REST APIs: the Data API for classic vaults, the Flow Vault APIs, the Detect v2 APIs and stored Detect configurations, the Pipelines APIs, and the Management API. It starts by routing you to the right API and host, then covers endpoints, request and response formats, authentication, errors, and copy-pastable curl examples checked against the bundled OpenAPI specifications. It also includes a guide for migrating deprecated Detect v1 calls to v2.

### Migrate SDK V1 to V2

**Claude Code slash command:** `/skyflow-skills:migrate-sdk-v1-to-v2`

The **migrate-sdk-v1-to-v2** skill guides you through migrating from Skyflow V1 SDKs to V2 SDKs. It covers authentication changes, client initialization updates, and request/response structure changes with SDK-specific migration patterns for Node.js, Python, Java, and Go. The skill includes V1 identification patterns, breaking changes documentation, a migration workflow, before/after code examples for common patterns, a troubleshooting guide, and test strategies.

### Quickstart: Node.js

**Claude Code slash command:** `/skyflow-skills:quickstart-node`

The **quickstart-node** skill sets up a new Node.js project with TypeScript, ES modules, and the `skyflow-node` SDK. It covers project initialization, TypeScript configuration, and package scripts, with optional steps for ESLint, Prettier, and CSpell.

### Quickstart: JS Browser (Elements)

**Claude Code slash command:** `/skyflow-skills:quickstart-js-browser`

The **quickstart-js-browser** skill sets up a standalone front-end project using Vite and the `skyflow-js` SDK to collect sensitive data with Skyflow Elements (secure, iframe-based input fields). It covers project scaffolding, Vite/TypeScript configuration, mounting Collect elements, handling validation and collect events, production hardening (token endpoints, env modes), and a troubleshooting guide.

## Learn More

- [Agent Skills specification](https://agentskills.io/specification)
- [Claude Code plugins documentation](https://code.claude.com/docs/en/plugins)
- [Cursor plugins documentation](https://cursor.com/docs/plugins)
