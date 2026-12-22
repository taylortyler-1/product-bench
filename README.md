# product-bench

**Status:** In Progress

A plugin marketplace of product management skills that draft, so PMs can decide.

`product-bench` open-sources a lightweight, Markdown-first product operating loop: taking a rough feature idea through discovery, into a lean PRD, and out to an engineering project ready for kickoff. Each skill produces a draft, and a person approves it before the next step starts. The AI handles the document work. You keep the decisions.

Packaged as a unified multi-platform marketplace with [fanout](https://github.com/taylortyler-1/fanout) and published to [product-bench-marketplace](https://github.com/taylortyler-1/product-bench-marketplace) for **Claude Code**, **Cursor**, **GitHub Copilot / VS Code**, **Codex (`agent-plugin`)**, and **Antigravity**.

## The idea: draft, don't decide

Most AI product tools try to write the final version. `product-bench` doesn't. Every skill is named `draft-*` because nothing it produces is final until a person approves it.

- **People own the problem.** Skills ask questions, separate known facts from assumptions, and never invent user research, metrics, or decisions.
- **Every step has an approver.** Each draft is reviewed before it feeds the next skill.
- **PRDs stay lean.** A PRD captures just what we're building: an objective, user stories with Gherkin scenarios, and a decision log. Discovery holds the problem framing and validation; engineering holds the implementation.
- **Engineers own the build.** The workflow stops at the engineering project. Developers design the technical approach and write their own tickets.
- **Markdown-first, modular by design.** `product-core` works anywhere with zero external tool setup, while the marketplace structure leaves room for optional tool-specific or platform-specific plugins later.

## Marketplace plugins

### `product-core` (`plugins/product-core`)

The Markdown-first core workflow. Works across all supported platforms.

| Skill | Purpose | Input | Output |
| --- | --- | --- | --- |
| `draft-discovery-project` | Frame discovery: define the audience, clarify the problem, prototype solutions, and validate them. | Rough feature idea or notes | Discovery project (Markdown) |
| `draft-prd` | Capture what we're building: objective, user stories with Gherkin scenarios, and a decision log. | Discovery project, rough notes, or conversation | Lean PRD (Markdown) |
| `draft-engineering-project` | Hand off an approved PRD as a delivery-ready engineering project without prescribing how to build it. | Approved PRD (and optional discovery project) | Engineering project kickoff (Markdown) |

```
Rough idea ──▶ draft-discovery-project ──▶ [Approve & Validate]
                                                   │
                                                   ▼
                                              draft-prd ──▶ [Approve PRD]
                                                                  │
                                                                  ▼
                                                     draft-engineering-project ──▶ [Engineering owns build & tickets]
```

You can run the full loop starting from a rough idea, or jump straight into `/draft-prd` from existing notes or a conversation.

## Install

Built plugins are published automatically to [taylortyler-1/product-bench-marketplace](https://github.com/taylortyler-1/product-bench-marketplace):

- **Claude Code:**
  ```sh
  claude plugin marketplace add taylortyler-1/product-bench-marketplace
  claude plugin install product-core@product-bench
  ```
- **Codex (`agent-plugin`):**
  ```sh
  codex plugin marketplace add taylortyler-1/product-bench-marketplace
  codex plugin add product-core@product-bench
  ```
- **VS Code / GitHub Copilot:** Add `"taylortyler-1/product-bench-marketplace"` to `chat.plugins.marketplaces` in VS Code settings, or run:
  ```sh
  copilot plugin marketplace add taylortyler-1/product-bench-marketplace
  ```
- **Cursor:** Open **Settings → Plugins → Add Marketplace** and import `https://github.com/taylortyler-1/product-bench-marketplace`, or run:
  ```sh
  cursor-agent plugin marketplace add https://github.com/taylortyler-1/product-bench-marketplace
  ```
- **Antigravity:** Clone [product-bench-marketplace](https://github.com/taylortyler-1/product-bench-marketplace) and install the plugin directory:
  ```sh
  agy plugin install ./plugins/antigravity/product-core
  ```

## Building the marketplace

Requires [fanout](https://github.com/taylortyler-1/fanout):

```bash
fanout validate
fanout build --force
```

`fanout build` writes the unified marketplace into `dist/`, including marketplace catalogs for Claude Code, Cursor, Copilot, and Codex (`agent-plugin`), plus built plugin packages for all configured platforms (including `dist/plugins/antigravity/product-core`).
