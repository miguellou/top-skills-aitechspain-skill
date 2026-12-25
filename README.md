<p align="center">
  <a href="https://www.aitechspain.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.png">
      <img src="assets/logo.png" alt="AI Tech Spain" width="220">
    </picture>
  </a>
</p>

<p align="center"><b>English</b> · <a href="README.es.md">Español</a></p>

# AI Tech Spain Top Skills

**Your AI agent, always up to date with the best skills for building software.**

There are thousands of skills for coding agents. With this one, your agent looks up the **top 10 in every category**, chosen each week by the team at [AI Tech Spain](https://www.aitechspain.com), and recommends the one that fits what you are doing.

> *The top 3 for SEO, the best skill for debugging or everything for DevOps: just ask.*

- **Up to date**: it reads the current selection every time you ask. Nothing to update.
- **Human judgment**: someone on our team reviews, tests and approves every skill.
- **No setup**: no keys, no sign-up, no MCP server.
- **Free and open**: works with Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI and other agents that support skills.

👉 **[Browse the top skills on the web](https://mcp.aitechspain.com)** (in Spanish)

## Install

From your project folder:

```bash
npx skills add miguellou/top-skills-aitechspain-skill
```

Add `--global` to have it in all your projects.

Prefer to do it by hand? Copy the [`skills/top-skills-aitechspain`](skills/top-skills-aitechspain) folder into your agent's skills folder; for Claude Code, that is `.claude/skills/`.

## How to use it

Ask in your own words, in any language. For example:

> Which skill do you recommend for code review?

> Give me the top 3 SEO skills and tell me which ones fit this project.

> Find the best skills for PostgreSQL and install the one I confirm.

> Look at this repository and suggest one skill for testing, one for security and one for CI/CD.

Your agent checks the ranking, compares the options with your project and explains its recommendation. If you want to install one, we ask it to read the skill first, tell you what it does and wait for your confirmation.

### What it covers

14 categories. The broader ones are split into subcategories, each with its own top 10:

| Category | Subcategories |
|---|---|
| **Architecture, design and planning** | Planning and specs · Software architecture |
| **Writing, refactoring and migrating code** | Web and frontend · Backend, APIs and languages · Mobile and desktop apps · Refactoring and migration |
| **Debugging and quality (QA)** | Testing and automation · Debugging · Code review |
| **DevOps, cloud and infrastructure** | CI/CD, containers and Kubernetes · Cloud and infrastructure as code · Git, branches and releases |
| **Security** | Secure code and auditing · Pentesting and incident response |
| **UX/UI** | Interface design · Design systems and accessibility · Animation, 3D and web graphics |
| **Databases and performance** | Databases · Performance and optimization |
| **Agents, MCP and context** | Agents, MCP and skill building · Memory and context · Browser and web data |
| **Governance and guardrails** | – |
| **Documentation** | – |
| **SEO/GEO** | – |
| **Observability and production support** | – |
| **Analytics and experimentation** | – |
| **Tracker integrations** | – |

## How we choose the skills

With human judgment. Every week we gather candidates and **someone on our team reviews them, tests them and decides** which ones make it and in what order. If a list has fewer than ten, it is because we prefer a short list to an untested one.

> [!WARNING]
> We do not accept payment for being listed or ranked higher. Approval is not a security audit: skills belong to third parties and may change after our review, so always read them before installing.

[More about how we choose](https://mcp.aitechspain.com/metodologia) (in Spanish)

## Using MCP? Connect directly

The same ranking is available as a **free public MCP server**, no sign-up needed. It also lets your assistant search skills by task or technology and check what changed this week.

**Claude Code**

```bash
claude mcp add --transport http aitechspain-skills https://mcp.aitechspain.com
```

**Codex**

```bash
codex mcp add aitechspain-skills --url https://mcp.aitechspain.com
```

**Cursor** (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "aitechspain-skills": { "url": "https://mcp.aitechspain.com" }
  }
}
```

**Claude, ChatGPT and others**: add a custom connector, without authentication, using `https://mcp.aitechspain.com`.

👉 **[Instructions for each assistant](https://mcp.aitechspain.com/#conectar)** (in Spanish)

| | Skill | MCP |
|---|---|---|
| Best for | Coding agents | Chat assistants too, such as Claude or ChatGPT |
| Setup | One file in your project | One connection in your assistant |
| Search and weekly changes | – | Yes |

Both use the same data, so you only need one.

## About AI Tech Spain

At [AI Tech Spain](https://www.aitechspain.com) we design, build and run **AI agents, automation and data platforms** for companies. We cover the whole journey, from first prototype to production: data, models, infrastructure, security and adoption.

- AI agents and multi-agent systems
- Intelligent process automation
- Generative AI and assistants connected to your knowledge
- Data engineering, analytics and predictive models

**Want AI agents working in your company?** [Tell us about your project](https://www.aitechspain.com/#contacto) or write to [info@aitechspain.com](mailto:info@aitechspain.com).

## License

[MIT](LICENSE) © 2026 Miguel Lou. It covers the contents of this repository; the listed skills belong to their authors and have their own licenses.
