<a id="top"></a>
<div align="center">

# 🧰 Agent Toolkit for Claude Code

🇧🇷 [Leia em português](README.pt-BR.md)

<img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&size=22&pause=1000&color=7C9CF7&center=true&vCenter=true&width=700&lines=A+team+of+agents+for+Claude+Code;Nothing+ships+until+it+actually+runs;Code+%C2%B7+Design+%C2%B7+Video+%C2%B7+Image+%C2%B7+Content" alt="Agent Toolkit" />

*A team of specialist agents for Claude Code, plus a map of tools for code,
design, video, image and content.*

[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Built for Claude Code](https://img.shields.io/badge/built%20for-Claude%20Code-CC785C.svg)](https://docs.claude.com/en/docs/claude-code)
[![Superpowers](https://img.shields.io/badge/requires-superpowers-8A2BE2.svg)](https://github.com/anthropics/claude-plugins-official)
[![Made in Brazil](https://img.shields.io/badge/made%20in-Brazil%20%F0%9F%87%A7%F0%9F%87%B7-009c3b.svg)](#)

</div>

> [!NOTE]
> The agent definitions, skills and docs are written in Brazilian Portuguese.
> Claude follows them no matter which language you prompt in. Agent names are
> file names, so they stay in Portuguese; each one is glossed in English below.

---

## 🧭 Contents

- [💡 The idea](#the-idea)
- [🚀 Getting started](#getting-started)
- [🚦 I need… → do this](#i-need)
- [🗺️ The workflow](#the-workflow)
- [🧑‍🤝‍🧑 The team](#the-team)
- [🧩 Skills](#skills)
- [🌙 Night guard](#night-guard)
- [🎯 Niches](#niches)
- [📚 Documentation](#documentation)
- [📋 Ready-made prompts](#prompts)
- [🙏 Credits](#credits)

---

## <a id="the-idea"></a>💡 The idea

An AI workflow with a rule almost none of them have: **nothing is done until
someone actually runs the system.**

The main session **orchestrates**: it understands the problem, decides and
delegates. It does not implement. Work goes to narrowly scoped specialists, each
with a clear "when to use" trigger and a **declared model tier**: searching files
doesn't need the most expensive model; an architecture decision does. At the end,
an agent that **doesn't read code** runs the real flow and comes back with
evidence. Without that evidence, the task stays open.

Three things most agent collections don't have:

> [!IMPORTANT]
> **🧪 1. Proof by execution, not by reading.** `analista-qa` runs the system
> with a real user's JWT, never with a service key, which bypasses RLS and makes
> every test pass. If it didn't run, the verdict is NOT PROVEN, and that blocks
> the commit.
>
> **🔁 2. The proof becomes a suite.** The `provas-de-regressao` skill saves what
> the QA agent ran into `provas/` and runs the whole suite before proving
> anything new.
>
> **💸 3. Cost as a design constraint.** A model tier per agent. Search on the
> cheap tier. Multi-agent only in the three cases where it pays off.

## <a id="getting-started"></a>🚀 Getting started

```bash
git clone https://github.com/giovannichitarrelli/toolkit-agents
cd toolkit-agents
./instalar.sh                 # 👀 dry run: shows what it would do
./instalar.sh --aplicar       # 📦 copies agents and skills into ~/.claude
```

Inside `claude`:

```
/plugin marketplace add anthropics/claude-plugins-official
/plugin install superpowers@claude-plugins-official
/plugin install context7@claude-plugins-official
/plugin install pr-review-toolkit@claude-plugins-official
/plugin install hookify@claude-plugins-official
```

Then adapt the three files in [`templates/`](templates/) by hand and restart the
session. Step by step in [📦 Installation](docs/01-instalacao.md).

## <a id="i-need"></a>🚦 I need… → do this

| I need… | Start with |
|---|---|
| 🆕 A new feature | `arquiteto-software` → [workflow](docs/02-fluxo.md) |
| 🐛 To fix a bug | `systematic-debugging` → `analista-qa` |
| 🗄️ A table, RLS policy or RPC | `arquiteto-dados` **before** any code |
| 🚀 To ship | `revisor-seguranca` + `analista-qa` |
| 🧬 A visual identity | prompt [`06-extrair-design-system`](prompts/06-extrair-design-system.md) |
| 🖥️ A screen or landing page | [🎨 Design & UI](docs/nichos/design-ui.md) |
| 🎬 Video | [🎬 Video](docs/nichos/video.md) |
| 🖼️ An image, post or carousel | [🖼️ Image](docs/nichos/imagem.md) |
| ✍️ A blog post | `especialista-seo` → `humanizer` |

Full table in [🧭 Niches](docs/nichos/README.md#-preciso-de--faça-isto).

<div align="right"><a href="#top">▲ back to top</a></div>

---

## <a id="the-workflow"></a>🗺️ The workflow

```mermaid
flowchart LR
    P["📝 Plan<br/>arquiteto-software"] --> DS["🎨 Design<br/>designer-ui"]
    DS --> D["🗄️ Data<br/>arquiteto-dados"]
    D --> E["🛠️ Build<br/>desenvolvedor · waves"]
    E --> R["🔍 Review in parallel<br/>revisor-codigo + revisor-seguranca"]
    R --> V["🧪 Prove<br/>analista-qa"]
    V --> C["✅ Commit"]

    SP(("⭐ Superpowers"))
    C7(("📚 Context7"))
    RTK(("🪙 RTK"))
    G(("🌙 Night guard"))
    S(("🔁 provas/"))

    SP -. discipline .-> P
    C7 -. real API docs .-> E
    RTK -. cheaper .-> E
    S -. regression .-> V
    V -. saves proof .-> S
    G -. nightly gates .-> C
```

The **`/dev`** lead skill drives it: type `/dev <what you want>` and the main
session calls each specialist at the right moment.

🎨 only runs when the task creates or changes a screen; 🗄️ only when it touches
the database. The security review runs alongside the code review whenever the
diff touches auth, webhooks, env vars, payments or RLS. 🧪 is never optional:
[here's why](docs/02-fluxo.md).

## <a id="the-team"></a>🧑‍🤝‍🧑 The team

> [!IMPORTANT]
> **Subagents can't call subagents.** In Claude Code, a dispatched agent can't
> dispatch another one. So the team has no "lead agent". It has a **lead skill**
> (`skills/dev/`) that runs in the main session, decides the next step and calls
> the right specialist.

**Dev team**, led by the `/dev` skill:

| | Agent | Role | Tier | When |
|---|---|---|---|---|
| 🐕 | `explorador-codigo` | code explorer | **cheap** | Finds code. Replaces `Explore` and `general-purpose` |
| 📝 | `arquiteto-software` | software architect | mid | Plans before any code (and writes PRDs). Task and wave tables |
| 🗄️ | `arquiteto-dados` | data architect | mid | Schema, migrations, RLS, indexes, views, RPCs, grants, **before** the developer |
| 🛠️ | `desenvolvedor` | developer | **high** | Implements from an approved plan. The only high-tier agent |
| 🔍 | `revisor-codigo` | code reviewer | mid | Bugs, flow gaps, contract drift, hardcoded values |
| 🛡️ | `revisor-seguranca` | security reviewer | mid | AppSec with OWASP/ASVS: IDOR, per-operation RLS, SECURITY DEFINER, grants, webhooks, CORS, SSRF, prompt injection, payments |
| 🏗️ | `engenheiro-infra` | infra engineer | mid | Capacity and cost: memory, CPU, quotas, plan vs config, peak load, load tests |
| 🧪 | `analista-qa` | QA analyst | mid | **Runs** the flow and comes back with proof. Closes the task |
| 🏴‍☠️ | `red-team` | red team | mid | Real pentest with throwaway accounts. **Only on explicit request**, never in the flow |

**Support** (joins the flow when the topic calls for it):

| | Agent | Role | Tier | When |
|---|---|---|---|---|
| 🎨 | `designer-ui` | UI designer | mid | Screen spec before the developer: tokens, states, motion, accessibility, real references (21st.dev) |
| 🔎 | `especialista-seo` | SEO specialist | mid | SEO and optimization for AI assistants |

> [!TIP]
> Adapt the cast to **your** domains. An agent for a domain you don't have is
> dead weight in the routing table.

## <a id="skills"></a>🧩 Skills

| | Skill | What it does |
|---|---|---|
| 🧭 | `dev` | Lead skill for the Dev team: `/dev` runs plan → design → data → build → review → prove |
| 🌊 | `ondas-paralelas` | Parallel waves: `Files:`/`Depends-on:`, disjoint files, and **implementers never commit** |
| 🧪 | `provas-de-regressao` | Turns the QA proof into a re-runnable script; catches regressions before proving anything new |
| 🚦 | `quality-gates` | Lint gates whose severity is set by the real violation count |

## <a id="night-guard"></a>🌙 Night guard

A local cron job that runs **the gates your project already has** and leaves a
report. Plain bash: **zero tokens**. Green prints nothing; red opens the first
session of the day with a warning.

[`templates/guarda-noturna/`](templates/guarda-noturna/) ·
[🌙 Night guard](docs/06-guarda-noturna.md)

<div align="right"><a href="#top">▲ back to top</a></div>

---

## <a id="niches"></a>🎯 Niches

Tools, skills and connectors grouped by area. Each page has the kit, when to use
each piece, installation and a prompt to get started.

| | Niche | Highlights |
|---|---|---|
| 💻 | [Code](docs/nichos/codigo.md) | Superpowers · waves · proofs · quality gates · Context7 · Graphify |
| 🎨 | [Design & UI](docs/nichos/design-ui.md) | shadcn · 21st.dev · Magic UI · Dribbble · Behance · Mobbin · best practices |
| 🎬 | [Video](docs/nichos/video.md) | Remotion · HyperFrames · claude-video · Higgsfield · Veo/Seedance · ElevenLabs |
| 🖼️ | [Image](docs/nichos/imagem.md) | Nano Banana 2 · Canva · Higgsfield |
| 🧪 | [Testing & browser](docs/nichos/testes-navegador.md) | Claude in Chrome · Playwright · agent-browser · DevTools MCP |
| ✍️ | [Content & SEO](docs/nichos/conteudo-seo.md) | `especialista-seo` · humanizer |
| 📄 | [Documents](docs/nichos/documentos.md) | docx · pdf · pptx · xlsx |
| ⚡ | [Automation](docs/nichos/automacao.md) | n8n · night guard · `/schedule` |

## <a id="documentation"></a>📚 Documentation

Docs are in Portuguese.

### 📖 Foundations

| | Doc | |
|---|---|---|
| 🔭 | [Overview](docs/00-visao-geral.md) | Why each piece exists, and what each one prevented |
| 📦 | [Installation](docs/01-instalacao.md) | From zero to a running workflow |
| 🗺️ | [The workflow](docs/02-fluxo.md) | The seven steps, and why the sixth isn't optional |

### ⚙️ How it works

| | Doc | |
|---|---|---|
| 🧪 | [Execution proofs](docs/03-provas.md) | The QA agent and the regression suite |
| 🌊 | [Parallel waves](docs/04-ondas.md) | When parallelizing is safe, and when it's just cost |
| 💸 | [Cost](docs/05-custo.md) | Tier per agent, context as cost, token proxy |
| 🌙 | [Night guard](docs/06-guarda-noturna.md) | The worker that spends no tokens |
| 🚦 | [Quality gates](docs/07-quality-gates.md) | A new rule lands as a warning, never as an error |

### 🛠️ Tools

| | Doc | |
|---|---|---|
| 🛠️ | [Tools reviewed](docs/08-ferramentas.md) | The 14 from vibe-coding-toolkit: what's in, what to install, what to skip |
| 🪝 | [Hooks](docs/09-hooks.md) | hookify guards, and a hook that fails open |
| 🧭 | [Niches](docs/nichos/README.md) | The "I need X → use Y" map |

## <a id="prompts"></a>📋 Ready-made prompts

| | Prompt | When |
|---|---|---|
| 🧼 | [Project sanity check](prompts/01-sanidade-do-projeto.md) | A verified map of a repo |
| 🌊 | [Wave plan](prompts/02-plano-em-ondas.md) | Approved plan → waves |
| 🔍 | [Multi-agent review](prompts/03-review-multiagente.md) | A big diff before commit |
| 🌙 | [Set up the night guard](prompts/04-montar-guarda.md) | Gate cron for a project |
| 🧪 | [First proof](prompts/05-primeira-prova.md) | After a PROVEN verdict |
| 🧬 | [Extract a design system](prompts/06-extrair-design-system.md) | Interview: logo + references → tokens |
| 🖥️ | [Screen from a reference](prompts/07-tela-a-partir-de-referencia.md) | Reference + tokens → screen |

➕ **9 prompts from vibe-coding-toolkit** (ESLint burndown, memory bootstrap,
splitting giant files…), in English, at
[`prompts/vibe-coding-toolkit/`](prompts/README.md#-do-vibe-coding-toolkit-matheus-gomes).

<div align="right"><a href="#top">▲ back to top</a></div>

---

## ✅ Requirements

- 🤖 [Claude Code](https://docs.claude.com/en/docs/claude-code)
- ⭐ `superpowers` plugin: `/plugin install superpowers@claude-plugins-official`
- 📚 `context7` plugin: current library docs, against hallucinated APIs
- 🪙 Optional: token proxy ([`templates/RTK.md`](templates/RTK.md))

## <a id="credits"></a>🙏 Credits

<details>
<summary><strong>Standing on the shoulders of giants (click to expand)</strong></summary>

<br/>

The documentation structure, the ideas of wave orchestration and of quality gates
as a tracked migration, and the prompts in
[`prompts/vibe-coding-toolkit/`](prompts/vibe-coding-toolkit/) come from
**[vibe-coding-toolkit](https://github.com/soumatheusgomes/vibe-coding-toolkit)**
by Matheus Gomes, under the MIT license. The agents, skills, night guard,
execution-proof model and niche guides are from this repository.

Third-party tools mentioned in the niches belong to their authors:
[Superpowers](https://github.com/anthropics/claude-plugins-official) ·
[Remotion](https://www.remotion.dev) ·
[HyperFrames](https://github.com/heygen-com/hyperframes) ·
[claude-video](https://github.com/bradautomates/claude-video) ·
[inference.sh](https://github.com/inference-sh/skills) ·
[ElevenLabs](https://github.com/elevenlabs/elevenlabs-mcp) ·
[Higgsfield](https://higgsfield.ai) ·
[Canva](https://www.canva.com) ·
[21st.dev](https://github.com/21st-dev/magic-mcp) ·
[shadcn/ui](https://ui.shadcn.com) ·
[Graphify](https://github.com/Graphify-Labs/graphify) ·
[agent-browser](https://github.com/vercel-labs/agent-browser) ·
[n8n-skills](https://github.com/czlonkowski/n8n-skills).

Background reading:
[Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)
and
[Multi-Agent Systems: When to Use Them](https://claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them),
both from Anthropic. The 3–10× cost figure the wave rule cites comes from the
second one.

</details>

## ⚖️ License

MIT. See [LICENSE](LICENSE).

<div align="center">

Made with 🤖 + ☕, one proof at a time.

</div>
