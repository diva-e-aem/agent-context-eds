# Custom Agent Instructions for Edge Delivery Services (EDS for AEM Sites and for Adobe Commerce) App Development

This repository contains EDS, AEM and Commerce-specific agent context to enhance the capabilities of AI coding agents when working with Edge Delivery Services in AEM Sites and Adobe Commerce web development.

## Adobe Guidelines for AI Tools

- This agent context is based on Adobe's guidelines: [Developing with AI Coding Agents](https://www.aem.live/developer/ai-coding-agents)
- Starter skills set based on [adobe/helix-website](https://github.com/adobe/helix-website)

## How Skills Work

Each skill is a directory in '.github/skills/skill-name/':
```
.github/skills/
  └── {skill-name}/
      ├── SKILL.md        # Main instructions (required)
      ├── scripts/        # Optional supporting scripts
      └── resources/      # Optional resources (examples, templates, etc.)
```

## How To Use

- Place at the root of your project or workspace. Or whereever else fits your local setup.
- AGENTS.md is usually placed inside the app folder.
- Fork/Clone/Download this repository and customize to fit your project needs.

## Agent Workflow

1. **Discover available skills** by running '.github/skills/discover-skills'
2. See [How Copilot uses skills](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills#how-copilot-uses-skills)

This agent context repo follows the [dotagents convention](https://github.com/bgreenwell/dotagents/tree/main) for standartizing agent context instructions across different LLM model providers.

💻 **Contributions are welcome!**

## Pre-requisites

- CLI commands and local dev environment variables in instruction files may need adjustment for your local setup.
- Install tools/MCP servers from .mcp.json on your IDE (add or remove as per your needs).

## Adobe AEM and EDS Agent Skills collections:

- [https://github.com/adobe/skills](https://github.com/adobe/skills)
- [https://github.com/adobe/helix-website/tree/main/.claude/skills](https://github.com/adobe/helix-website/tree/main/.claude/skills)

## MCP Servers for AEM development:

- [Helix MCP Server](https://github.com/cloudadoption/helix-mcp) - Tools for developers and administators of sites deployed with AEM Edge Delivery Services and Document Authoring.

- [Adobe AI Registry - MCP Servers and Agent Skills](https://developer.adobe.com/internals/mcp-registry-web-app) 

---

## AI Agents: Power Tools for Developers 🎉

- Plan before you build, steer as you go!

---
