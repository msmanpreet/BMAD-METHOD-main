---
title: "How to Install macquarieai"
description: Step-by-step guide to installing macquarieai in your project
sidebar:
  order: 1
---

Use the `npx macquarieai-method install` command to set up macquarieai in your project with your choice of modules and AI tools.

If you want to use a non interactive installer and provide all install options on the command line, see [this guide](./non-interactive-installation.md).

## When to Use This

- Starting a new project with macquarieai
- Adding macquarieai to an existing codebase
- Update the existing macquarieai Installation

:::note[Prerequisites]
- **Node.js** 24+ (required for the installer)
- **Git** (recommended)
- **AI tool** (Claude Code, Cursor, or similar)
:::

## Steps

### 1. Run the Installer

```bash
npx macquarieai-method install
```

:::tip[Bleeding edge]
To install the latest from the main branch (may be unstable):
```bash
npx github:macquarieai-code-org/macquarieai-METHOD install
```
:::

### 2. Choose Installation Location

The installer will ask where to install macquarieai files:

- Current directory (recommended for new projects if you created the directory yourself and ran from within the directory)
- Custom path

### 3. Select Your AI Tools

Pick which AI tools you use:

- Claude Code
- Cursor
- Others

Each tool has its own way of integrating commands. The installer creates tiny prompt files to activate workflows and agents — it just puts them where your tool expects to find them.

### 4. Choose Modules

The installer shows available modules. Select whichever ones you need — most users just want **macquarieai Method** (the software development module).

### 5. Follow the Prompts

The installer guides you through the rest — custom content, settings, etc.

## What You Get

```text
your-project/
├── _macquarieai/
│   ├── bmm/            # Your selected modules
│   │   └── config.yaml # Module settings (if you ever need to change them)
│   ├── core/           # Required core module
│   └── ...
├── _macquarieai-output/       # Generated artifacts
├── .claude/            # Claude Code commands (if using Claude Code)
└── .kiro/              # Kiro steering files (if using Kiro)
```

## Verify Installation

Run `/macquarieai-help` to verify everything works and see what to do next.

**macquarieai-Help is your intelligent guide** that will:
- Confirm your installation is working
- Show what's available based on your installed modules
- Recommend your first step

You can also ask it questions:
```
/macquarieai-help I just installed, what should I do first?
/macquarieai-help What are my options for a SaaS project?
```

## Troubleshooting

**Installer throws an error** — Copy-paste the output into your AI assistant and let it figure it out.

**Installer worked but something doesn't work later** — Your AI needs macquarieai context to help. See [How to Get Answers About macquarieai](./get-answers-about-macquarieai.md) for how to point your AI at the right sources.
