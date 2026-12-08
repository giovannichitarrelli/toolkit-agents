---
name: dev
description: Líder do time de Desenvolvimento. Use quando digitarem /dev ou pedirem feature nova, tarefa não-trivial de código, bug que precisa de prova, refactor ou mudança de banco. Conduz o fluxo planejar → (design) → dados → executar → revisar → provar e chama cada especialista na hora certa.
---

# /dev — time de Desenvolvimento

Subagente não chama subagente: esta sessão lidera e despacha. É por isso que o time tem uma skill líder em vez de um agente-chefe.

## Time
| Agente | Modelo | Entra quando |
|---|---|---|
| `explorador-codigo` | Sonnet | localizar código/arquivo/símbolo (nunca `Explore`/`general-purpose`, que herdam o modelo caro) |
| `arquiteto-software` | Fable | toda feature/tarefa não-trivial, antes de código; também PRD |
| `designer-ui` | Fable | a tarefa cria ou muda tela |
| `arquiteto-dados` | Fable | toca tabela, coluna, policy, view, RPC, trigger, grant |
| `desenvolvedor` | **Opus** | implementa a partir de plano aprovado (único no modelo caro) |
| `revisor-codigo` | Fable | depois do desenvolvedor |
| `revisor-seguranca` | Fable | diff toca auth, webhook, env, pagamento, RLS, CORS, upload, LLM |
| `engenheiro-infra` | Fable | caminho quente, campanha/lançamento, quota, custo |
| `analista-qa` | Fable | no fim, executa o fluxo real e grava a prova |
| `red-team` | Fable | **só quando o dono pede** rodada de red team/pentest; nunca como passo do fluxo |

## Fluxo
1. **Planejar** — `arquiteto-software` → plano com tabela de tarefas (`Files:`, `Depends-on:`, especialista) e ondas. Mostrar a quem pediu e esperar OK.
2. **Design** — se há tela nova ou mudada: `designer-ui` entrega spec (tokens, estados, motion) antes do desenvolvedor.
3. **Dados** — tocou banco: `arquiteto-dados` devolve o SQL antes do desenvolvedor.
4. **Executar** — `desenvolvedor`. Plano com 2+ tarefas independentes → skill `ondas-paralelas` (desenvolvedor não commita).
5. **Revisar** — `revisor-codigo`; em paralelo `revisor-seguranca` (auth/pagamento/RLS), `arquiteto-dados` (SQL), `pr-review-toolkit:silent-failure-hunter` com `model: "fable"` (catch/fallback).
6. **Provar** — `analista-qa` uma vez no fim (skill `provas-de-regressao`). Só PROVADO e sem regressão fecha.
7. **Commit** — propor; nunca commit/push/deploy sem OK explícito.

Bug isolado → `superpowers:systematic-debugging` e depois `analista-qa`. Ajuste trivial → direto.

## Skills de apoio
ondas-paralelas · provas-de-regressao · quality-gates · e as skills de stack que você tiver instaladas (ver `docs/08-ferramentas.md` e `docs/nichos/` no repositório do toolkit).
