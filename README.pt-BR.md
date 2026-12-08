<a id="topo"></a>
<div align="center">

# 🧰 Toolkit de agentes

🇺🇸 [Read in English](README.md)

<img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&size=22&pause=1000&color=7C9CF7&center=true&vCenter=true&width=700&lines=Um+time+de+agentes+para+o+Claude+Code;Nada+fecha+sem+executar+de+verdade;C%C3%B3digo+%C2%B7+Design+%C2%B7+V%C3%ADdeo+%C2%B7+Imagem+%C2%B7+Conte%C3%BAdo" alt="Toolkit de agentes" />

*Um time de agentes especialistas para o Claude Code — e o mapa de ferramentas
para código, design, vídeo, imagem e conteúdo.*

[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Feito para Claude Code](https://img.shields.io/badge/feito%20para-Claude%20Code-CC785C.svg)](https://docs.claude.com/en/docs/claude-code)
[![Superpowers](https://img.shields.io/badge/requer-superpowers-8A2BE2.svg)](https://github.com/anthropics/claude-plugins-official)
[![Feito no Brasil](https://img.shields.io/badge/feito%20no-Brasil%20%F0%9F%87%A7%F0%9F%87%B7-009c3b.svg)](#)

</div>

---

## 🧭 Índice

- [💡 A ideia](#a-ideia)
- [🚀 Comece por aqui](#comece-por-aqui)
- [🚦 Preciso de… → faça isto](#preciso-de)
- [🗺️ O fluxo](#o-fluxo)
- [🧑‍🤝‍🧑 O time](#o-time)
- [🧩 As skills](#as-skills)
- [🌙 O guarda noturna](#o-guarda-noturna)
- [🎯 Nichos](#nichos)
- [📚 Documentação](#documentacao)
- [📋 Prompts prontos](#prompts-prontos)
- [🙏 Créditos](#creditos)

---

## <a id="a-ideia"></a>💡 A ideia

Um fluxo de IA com uma regra que quase nenhum tem: **nada fecha sem alguém
executar o sistema de verdade.**

A sessão principal **orquestra**: entende o problema, decide, delega. Ela não
implementa. O trabalho vai para especialistas de escopo estreito, cada um com um
gatilho claro de "quando usar" e um **tier de modelo declarado** — busca em
arquivo não precisa do modelo mais caro; decisão de arquitetura precisa. No fim,
um agente que **não lê código** executa o fluxo real e volta com evidência. Sem
essa evidência, a tarefa não fecha.

Três coisas que a maioria das coleções não tem:

> [!IMPORTANT]
> **🧪 1. Prova de execução, não de leitura.** O `analista-qa` roda o sistema
> com JWT de usuário real — nunca com chave de serviço, que fura RLS e faz todo
> teste passar. Se não rodou, o veredito é NÃO PROVADO, e isso bloqueia o commit.
>
> **🔁 2. A prova vira suíte.** A skill `provas-de-regressao` grava o que o
> analista-qa executou em `provas/` e roda a suíte inteira antes de provar
> qualquer coisa nova.
>
> **💸 3. Custo como restrição de projeto.** Tier de modelo por agente. Busca no
> tier barato. Multiagente só nos três casos em que se paga.

## <a id="comece-por-aqui"></a>🚀 Comece por aqui

```bash
git clone https://github.com/giovannichitarrelli/toolkit-agents
cd toolkit-agents
./instalar.sh                 # 👀 prévia: mostra o que faria
./instalar.sh --aplicar       # 📦 copia agentes e skills para ~/.claude
```

Dentro do `claude`:

```
/plugin marketplace add anthropics/claude-plugins-official
/plugin install superpowers@claude-plugins-official
/plugin install context7@claude-plugins-official
/plugin install pr-review-toolkit@claude-plugins-official
/plugin install hookify@claude-plugins-official
```

Depois adapte os três arquivos de [`templates/`](templates/) à mão e reinicie a
sessão. Passo a passo em [📦 Instalação](docs/01-instalacao.md).

## <a id="preciso-de"></a>🚦 Preciso de… → faça isto

| Preciso de… | Comece por |
|---|---|
| 🆕 Feature nova | `arquiteto-software` → [fluxo](docs/02-fluxo.md) |
| 🐛 Consertar bug | `systematic-debugging` → `analista-qa` |
| 🗄️ Tabela, RLS, RPC | `arquiteto-dados` **antes** do código |
| 🚀 Publicar | `revisor-seguranca` + `analista-qa` |
| 🧬 Identidade visual | prompt [`06-extrair-design-system`](prompts/06-extrair-design-system.md) |
| 🖥️ Tela ou landing | [🎨 Design e UI](docs/nichos/design-ui.md) |
| 🎬 Vídeo | [🎬 Vídeo](docs/nichos/video.md) |
| 🖼️ Imagem, post, carrossel | [🖼️ Imagem](docs/nichos/imagem.md) |
| ✍️ Artigo de blog | `especialista-seo` → `humanizer` |

Tabela completa em [🧭 Nichos](docs/nichos/README.md#-preciso-de--faça-isto).

<div align="right"><a href="#topo">▲ voltar ao topo</a></div>

---

## <a id="o-fluxo"></a>🗺️ O fluxo

```mermaid
flowchart LR
    P["📝 Planejar<br/>arquiteto-software"] --> DS["🎨 Design<br/>designer-ui"]
    DS --> D["🗄️ Dados<br/>arquiteto-dados"]
    D --> E["🛠️ Executar<br/>desenvolvedor · ondas"]
    E --> R["🔍 Revisar em paralelo<br/>revisor-codigo + revisor-seguranca"]
    R --> V["🧪 Provar<br/>analista-qa"]
    V --> C["✅ Commit"]

    SP(("⭐ Superpowers"))
    C7(("📚 Context7"))
    RTK(("🪙 RTK"))
    G(("🌙 Guarda noturna"))
    S(("🔁 provas/"))

    SP -. disciplina .-> P
    C7 -. API real .-> E
    RTK -. barateia .-> E
    S -. regressão .-> V
    V -. grava prova .-> S
    G -. gates toda noite .-> C
```

Quem conduz é a skill líder **`/dev`**: você digita `/dev <o que quer>` e a
sessão principal chama cada especialista na hora certa.

O 🎨 só entra quando a tarefa cria ou muda tela; o 🗄️, quando toca banco. A
revisão de segurança roda junto com a de código quando o diff toca auth, webhook,
env, pagamento ou RLS. O 🧪 nunca é opcional —
[por quê](docs/02-fluxo.md).

## <a id="o-time"></a>🧑‍🤝‍🧑 O time

> [!IMPORTANT]
> **Subagente não chama subagente.** No Claude Code, um agente despachado não
> consegue despachar outro. Por isso o time não tem um "agente-chefe": tem uma
> **skill líder** (`skills/dev/`) que roda na sessão principal, decide o passo e
> chama o especialista certo.

**Time Dev** — liderado pela skill `/dev`:

| | Agente | Tier | Quando |
|---|---|---|---|
| 🐕 | `explorador-codigo` | **barato** | Localiza código. Substitui `Explore` e `general-purpose` |
| 📝 | `arquiteto-software` | médio | Planeja antes de qualquer código (e escreve PRD). Tabela de tarefas e de ondas |
| 🗄️ | `arquiteto-dados` | médio | Schema, migration, RLS, índice, view, RPC, grant — **antes** do desenvolvedor |
| 🛠️ | `desenvolvedor` | **alto** | Implementa a partir de plano aprovado. O único no tier alto |
| 🔍 | `revisor-codigo` | médio | Bug, furo de fluxo, drift de contrato, hardcode |
| 🛡️ | `revisor-seguranca` | médio | AppSec com OWASP/ASVS: IDOR, RLS por operação, SECURITY DEFINER, grants, webhook, CORS, SSRF, prompt injection, pagamento |
| 🏗️ | `engenheiro-infra` | médio | Capacidade e custo: memória, CPU, quotas, plano × config, pico, teste de carga |
| 🧪 | `analista-qa` | médio | **Executa** o fluxo e volta com prova. Fecha a tarefa |
| 🏴‍☠️ | `red-team` | médio | Pentest de verdade com contas efêmeras. **Só sob pedido explícito**, nunca no fluxo |

**De apoio** (entram no fluxo quando o assunto pede):

| | Agente | Tier | Quando |
|---|---|---|---|
| 🎨 | `designer-ui` | médio | Spec de tela antes do desenvolvedor: tokens, estados, motion, acessibilidade, referência real (21st.dev) |
| 🔎 | `especialista-seo` | médio | SEO e otimização para assistentes de IA |

> [!TIP]
> Adapte o elenco aos **seus** domínios. Agente para domínio que você não tem é
> peso morto na tabela de roteamento.

## <a id="as-skills"></a>🧩 As skills

| | Skill | O que faz |
|---|---|---|
| 🧭 | `dev` | Skill líder do time Dev: `/dev` conduz planejar → design → dados → executar → revisar → provar |
| 🌊 | `ondas-paralelas` | Plano em ondas: `Files:`/`Depends-on:`, arquivos disjuntos, e **implementador nunca commita** |
| 🧪 | `provas-de-regressao` | A prova do analista-qa vira script re-rodável; pega regressão antes de provar coisa nova |
| 🚦 | `quality-gates` | Gates de lint com severidade decidida pela contagem real de violações |

## <a id="o-guarda-noturna"></a>🌙 O guarda noturna

Um cron local que roda **os gates que o seu projeto já tem** e deixa um
relatório. Bash puro: **zero token**. Verde não imprime nada; vermelho abre a
primeira sessão do dia com o aviso.

[`templates/guarda-noturna/`](templates/guarda-noturna/) ·
[🌙 Guarda noturna](docs/06-guarda-noturna.md)

<div align="right"><a href="#topo">▲ voltar ao topo</a></div>

---

## <a id="nichos"></a>🎯 Nichos

Ferramentas, skills e conectores organizados por área. Cada página tem o kit,
quando usar cada peça, instalação e um prompt para começar.

| | Nicho | Destaques |
|---|---|---|
| 💻 | [Código](docs/nichos/codigo.md) | Superpowers · ondas · provas · quality gates · Context7 · Graphify |
| 🎨 | [Design e UI](docs/nichos/design-ui.md) | shadcn · 21st.dev · Magic UI · Dribbble · Behance · Mobbin · boas práticas |
| 🎬 | [Vídeo](docs/nichos/video.md) | Remotion · HyperFrames · claude-video · Higgsfield · Veo/Seedance · ElevenLabs |
| 🖼️ | [Imagem](docs/nichos/imagem.md) | Nano Banana 2 · Canva · Higgsfield |
| 🧪 | [Testes e navegador](docs/nichos/testes-navegador.md) | Claude in Chrome · Playwright · agent-browser · DevTools MCP |
| ✍️ | [Conteúdo e SEO](docs/nichos/conteudo-seo.md) | `especialista-seo` · humanizer |
| 📄 | [Documentos](docs/nichos/documentos.md) | docx · pdf · pptx · xlsx |
| ⚡ | [Automação](docs/nichos/automacao.md) | n8n · guarda noturna · `/schedule` |

## <a id="documentacao"></a>📚 Documentação

### 📖 Fundamentos

| | Doc | |
|---|---|---|
| 🔭 | [Visão geral](docs/00-visao-geral.md) | Por que cada peça existe, e o que cada uma evitou |
| 📦 | [Instalação](docs/01-instalacao.md) | Do zero ao fluxo rodando |
| 🗺️ | [O fluxo](docs/02-fluxo.md) | Os sete passos, e por que o sexto não é opcional |

### ⚙️ Como funciona

| | Doc | |
|---|---|---|
| 🧪 | [Provas de execução](docs/03-provas.md) | O analista-qa e a suíte de regressão |
| 🌊 | [Ondas paralelas](docs/04-ondas.md) | Quando paralelizar é seguro, e quando é despesa |
| 💸 | [Custo](docs/05-custo.md) | Tier por agente, contexto como custo, proxy de tokens |
| 🌙 | [Guarda noturna](docs/06-guarda-noturna.md) | O worker que não gasta token |
| 🚦 | [Quality gates](docs/07-quality-gates.md) | Regra nova entra como aviso, nunca como erro |

### 🛠️ Ferramentas

| | Doc | |
|---|---|---|
| 🛠️ | [Ferramentas avaliadas](docs/08-ferramentas.md) | As 14 do vibe-coding-toolkit: o que já está, o que instalar, o que pular |
| 🪝 | [Hooks](docs/09-hooks.md) | Travas do hookify e hook que falha aberto |
| 🧭 | [Nichos](docs/nichos/README.md) | O mapa "preciso de X → use Y" |

## <a id="prompts-prontos"></a>📋 Prompts prontos

| | Prompt | Quando |
|---|---|---|
| 🧼 | [Sanidade do projeto](prompts/01-sanidade-do-projeto.md) | Mapa verificado de um repo |
| 🌊 | [Plano em ondas](prompts/02-plano-em-ondas.md) | Plano aprovado → ondas |
| 🔍 | [Review multiagente](prompts/03-review-multiagente.md) | Diff grande antes de commit |
| 🌙 | [Montar o guarda](prompts/04-montar-guarda.md) | Cron de gates num projeto |
| 🧪 | [Primeira prova](prompts/05-primeira-prova.md) | Depois de um PROVADO |
| 🧬 | [Extrair design system](prompts/06-extrair-design-system.md) | Entrevista: logo + referências → tokens |
| 🖥️ | [Tela a partir de referência](prompts/07-tela-a-partir-de-referencia.md) | Referência + tokens → tela |

➕ **9 prompts do vibe-coding-toolkit** (burndown de ESLint, memory bootstrap,
quebra de arquivo gigante…) em
[`prompts/vibe-coding-toolkit/`](prompts/README.md#-do-vibe-coding-toolkit-matheus-gomes).

<div align="right"><a href="#topo">▲ voltar ao topo</a></div>

---

## ✅ Requisitos

- 🤖 [Claude Code](https://docs.claude.com/en/docs/claude-code)
- ⭐ Plugin `superpowers` — `/plugin install superpowers@claude-plugins-official`
- 📚 Plugin `context7` — documentação atual de lib, contra API alucinada
- 🪙 Opcional: proxy de tokens ([`templates/RTK.md`](templates/RTK.md))

## <a id="creditos"></a>🙏 Créditos

<details>
<summary><strong>Em cima de ombros de gigantes — clique para expandir</strong></summary>

<br/>

A estrutura de documentação, as ideias de orquestração em ondas e de quality
gates como migração rastreada, e os prompts em
[`prompts/vibe-coding-toolkit/`](prompts/vibe-coding-toolkit/) vêm do
**[vibe-coding-toolkit](https://github.com/soumatheusgomes/vibe-coding-toolkit)**,
de Matheus Gomes, sob licença MIT. Os agentes, as skills, o guarda noturna, o
modelo de prova de execução e os guias de nicho são deste repositório.

Ferramentas de terceiros citadas nos nichos pertencem aos seus autores:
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

Leitura de origem:
[Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)
e
[Multi-Agent Systems: When to Use Them](https://claude.com/blog/building-multi-agent-systems-when-and-how-to-use-them),
da Anthropic — o custo de 3–10× que a regra de ondas cita sai do segundo.

</details>

## ⚖️ Licença

MIT — veja [LICENSE](LICENSE).

<div align="center">

Feito com 🤖 + ☕, uma prova de cada vez.

</div>
