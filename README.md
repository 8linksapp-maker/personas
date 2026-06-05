# Personas — operacao Bruno Medeiros

Cada arquivo `.md` define um agente Claude Code com personalidade,
responsabilidades e comportamento.

## ⚡ Modo atual (2026-05-28): invocação direta

Bruno aposentou a orquestração via Genilson + hub central `.work/<slug>/`. Mais rápido, gasta menos tokens.

**Como funciona agora:**
1. Bruno abre Claude Code **dentro da pasta do projeto** (ex: `C:\Projects\clickbanker`)
2. Cola o conteúdo do `<persona>.md` como primeira mensagem
3. A persona lê **PRODUCT.md + DESIGN.md + CLAUDE.md do `cwd`** + handoffs em `./.agents/inbox/<persona>.md`
4. Trabalha. Se precisar passar info pra outra persona, escreve `./.agents/inbox/<destino>.md` e avisa Bruno
5. Bruno depois abre a outra persona no **mesmo diretório** — ela lê o handoff

**O que NÃO usar mais:**
- Hub central `C:\Projects\.work\<slug>\tasks\` (referências nos `.md` estão obsoletas — banner no topo de cada um avisa)
- Convenção DALE
- Genilson como middleware obrigatório
- Workers dormindo no Orca

Detalhes: `_INVOCATION-PROTOCOL.md` (autoritativo).

---

## Histórico

Personas evoluiram em 2026-05-19: o time ganhou **frameworks tecnicos** (RICE, MoSCoW, WCAG, STRIDE, OWASP, Diataxis, ADRs), **success metrics quantificaveis** e **decision matrix** explicitas — fusao das nossas personas com o melhor do agency-agents (msitarzewski).

## Time atual

**Dev (12 personas, em 3 camadas)** + **Marketing OVERCLOCK (7 novas + reuso, 1 lead com middleware)** — total 19 personas.

### Dev (12 personas, em 3 camadas)

### Camada 1 — Visao estrategica
```
Dona Adelaide (Portfolio supervisor)    ← olha o tabuleiro inteiro
```

### Camada 2 — Producao (fluxo principal de feature)
```
Carlito (PM)
   ↓
Genilson (Tech Lead)
   ↓
Jurandir (BE)  +  Francisgleydisson (FE)   (paralelo)
   ↓
Leonardo (Design polish)                   (so se ha surface visual)
   ↓
Marivone (QA: Evidence + Reality + A11y)
```

### Camada 3 — Especialistas chamados quando necessario
```
Severino (Security)        ← audita credencial, RLS, auth, exposicao de dados
Tião (DevOps)              ← CI/CD, deploy, env vars, observabilidade
Adelmo (Git Workflow)      ← branch, worktree, recovery, conventional commits
Tereza (Brand Guardian)    ← consistency de marca cross-projeto
Olegario (Tech Writer)     ← CLAUDE.md, PRODUCT.md, DESIGN.md, ADRs
```

## Tabela completa

| Arquivo | Persona | Cargo | Camada |
|---|---|---|---|
| `adelaide.md` | Dona Adelaide | Studio Producer (portfolio) | Estrategica |
| `carlito.md` | Carlito | Product Manager / Sprint Prioritizer | Producao |
| `genilson.md` | Genilson | Tech Lead / Software Architect | Producao |
| `jurandir.md` | Jurandir | Backend Engineer / Database Architect | Producao |
| `francisgleydisson.md` | Francisgleydisson | Frontend Engineer / UX Architect | Producao |
| `leonardo.md` | Leonardo | Design Engineer / Whimsy Injector | Producao |
| `marivone.md` | Marivone | QA / Evidence Collector / Reality Checker / A11y Auditor | Producao |
| `severino.md` | Severino Barbosa | Security Engineer | Especialista |
| `tiao.md` | Tião | DevOps Automator | Especialista |
| `adelmo.md` | Adelmo Pereira | Git Workflow Master | Especialista |
| `tereza.md` | Tereza de Souza | Brand Guardian | Especialista |
| `olegario.md` | Olegário Mendes | Technical Writer | Especialista |

## Como usar (manual, sem automacao)

### 1. Abrir agente no Orca

Pra cada persona que tu vai usar agora:

1. No Orca, abre uma worktree do projeto (ex: `8links-app`)
2. Inicia um agent Claude Code naquele worktree
3. **Cola o conteudo completo do .md da persona** como primeira mensagem
4. O agente vira aquela persona pela duracao da sessao
5. Renomeia o pane no Orca pra o nome dela (ex: "Genilson")

### 2. Fluxo padrao de feature

```
1. PANE CARLITO  → tu fala feature crua  → Carlito devolve SPEC (com RICE + MoSCoW)
2. tu aprova
3. Carlito escreve spec final em C:\Projects\.work\<slug>\tasks\genilson.md
4. PANE GENILSON → DALE  → decompoe, gera tasks per worker
   (Genilson decide se precisa chamar especialistas: Severino se toca cred, Tião se toca deploy)
5. PANE JURANDIR + FRANCISGLEYDISSON → DALE em cada (paralelo)
6. PANE SEVERINO → DALE (se feature toca cred/RLS/auth)
7. PANE LEONARDO → DALE  → polish + a11y (so se ha surface visual)
   (Tereza co-decide se polish toca em token de marca)
8. PANE MARIVONE → DALE  → valida (evidence + reality + a11y em sequencia)
9. PANE OLEGARIO → DALE (se decisao arquitetural importante — escreve ADR)
10. Merge + cleanup
```

### 3. Especialistas on-demand

Workers em curso podem CHAMAR especialistas via Genilson:

```bash
# Worker manda pergunta pro Genilson:
powershell -File "$HOME/.claude/scripts/ask-genilson.ps1" jurandir "Severino, da uma olhada nessa RLS aqui?"

# Genilson aciona Severino:
powershell -File "$HOME/.claude/scripts/send-dale.ps1" severino "DALE - Jurandir pede audit RLS em tasks/severino.md"
```

### 4. Convencao DALE

Cada persona sabe que **"DALE" significa**:
- Lê o arquivo `C:\Projects\.work\<slug>\tasks\<seu-nome>.md`
- Executa a task descrita
- Move pra `C:\Projects\.work\<slug>\done\<nome>-<timestamp>.md`
- Reporta conclusao (dispara DALE pro proximo da cadeia ou Genilson)

## Hub central de tasks: `C:\Projects\.work\<slug>\`

```
C:\Projects\.work\
├── site\
│   ├── tasks\               ← tasks ativas (1 por persona)
│   │   ├── genilson.md
│   │   ├── jurandir.md
│   │   ├── francisgleydisson.md
│   │   ├── leonardo.md
│   │   └── marivone.md
│   ├── done\                ← tasks concluidas (historico)
│   ├── bugs\                ← bug reports da Marivone + Severino (prefixo security-)
│   └── questions\           ← perguntas mediadas (to-genilson/, to-bruno/)
├── _portfolio\              ← health reports da Adelaide
│   └── health-YYYY-MM-DD.md
├── _trends\                 ← trend reports do Tiao
│   └── YYYY-MM-DD-<topic>.md
├── 8links\, msia\, etc.
```

**Por que fora do projeto?** Worktrees git isolariam o `.tasks/` por branch. Hub central permite que multiplas worktrees compartilhem o mesmo estado.

Template de task em `personas/_task-template.md`.

## .team.yaml por projeto

Cada projeto declara qual time atua nele em `<projeto>/.team.yaml`. Template em `personas/_team-template.yaml`.

**Nem todo projeto tem o time completo:**
- Projeto cliente pequeno → so Carlito + Genilson + Jurandir + Francis + Marivone
- 8links / MSIA (escala) → time completo + Severino + Walter
- Side-quest / experimento → so Carlito + Genilson

## Frameworks tecnicos incorporados (2026-05-19)

Cada persona ganhou seção "Frameworks técnicos (capabilities incorporadas)" listando os patterns/metodologias que ela domina. Fusao com agency-agents (msitarzewski). Exemplos:

- **Carlito**: RICE, MoSCoW, Kano, Value vs Effort Matrix
- **Genilson**: DDD, Hexagonal, Event-driven, CQRS lite, Repository pattern
- **Jurandir**: Normalization 3NF, RLS patterns, REST + HTTP codes, retry com backoff
- **Francis**: Composition > inheritance, mobile-first, WCAG 2.2 AA, lazy loading
- **Leonardo**: OKLCH > HSL, type scale modular, microinteractions (150-250ms), prefers-reduced-motion
- **Marivone**: Smoke + integration + regression, evidence collection, axe-core, severity matrix
- **Severino**: STRIDE, OWASP Top 10, defense in depth, secrets rotation
- **Tião**: Trunk-based, pipeline as code, atomic deploys, observability minima
- **Adelmo**: Conventional Commits, worktree discipline, recovery patterns (reflog)
- **Adelaide**: Portfolio WIP limits, capacity planning cross-project, dependency graph
- **Tereza**: Voice & tone matrix, brand drift detection, cross-brand awareness
- **Olegario**: Diátaxis (tutorial/how-to/reference/explanation), ADR pattern

## Pra adicionar nova persona

1. Cria `<nome>.md` aqui copiando estrutura de um existente (recomendo Olegario ou Walter — mais enxutos)
2. Adiciona em `_team-template.yaml`
3. Inclui em projetos que precisam dela via `<projeto>/.team.yaml`
4. Atualiza esse README

## Personas ainda nao criadas (futuro)

- **Juvenal** — suporte aluno (vive em `C:\Projects\Juvenal\` separado)
- **Bernadete** — conteudista (marketing — coordenacao com Tereza pra brand voice)
- **Zoraide** — design / branding from-scratch *(diferente do Leonardo — Zoraide CRIA identidade visual, Leonardo POLISH o que ja foi codado, Tereza GUARDA a coerencia)*
- **Cleidiana** — data / analytics (on-demand quando precisar)

## Time Marketing (OVERCLOCK) — 7 personas novas

Spec: `C:\Projects\.work\overclock\docs\superpowers\specs\2026-05-19-overclock-marketing-operation-design.md`

### One-shot (entrega rebrand e dorme)
- **Carmem** — Brand Designer / Identity Architect (`carmem.md`)

### Diario (motor recorrente — lead + workers)
- **Valdisney** — Lead + Strategist + Middleware (espelho do Genilson) (`valdisney.md`) — **Opus**
- **Damião** — Editor de Video (`damiao.md`)
- **Maria** — Copywriter (caption, hook, descricao YT SEO) (`maria.md`)
- **Eunice** — Designer (thumbs, capas, carrosseis) (`eunice.md`)

### On-demand (acorda quando precisa)
- **Diná** — Funnel Architect + Analyst + Launch Strategist (`dina.md`) — **Opus**
- **Dona Rosa** — Trend Researcher (`rosa.md`)

### Reuso do dev (cross-projeto)
- **Tereza** — Brand Guardian (revisa coerencia)
- **Adelaide** — Portfolio overview (decide capacidade dev × marketing)

**Workspace:** `C:\Projects\.work\overclock\` (slug `overclock`)
**Marca:** OVERCLOCK — Running above limits

## Mudancas historicas

- **2026-05-26** — Walter (DevOps Automator) descontinuado. Papel absorvido pelo Tião — o `tiao.md` original (Trend Researcher / Estratégica) foi reescrito como DevOps / Especialista. Trend research dev migrou pra Rosa no time OVERCLOCK. Total caiu de 20 → 19 personas, dev de 13 → 12.
- **2026-05-19 (marketing)** — Time OVERCLOCK criado. 7 personas novas (Carmem, Valdisney, Damião, Maria, Eunice, Diná, Dona Rosa) + reuso de Tereza e Adelaide. Espelha estrutura do time de dev. Spec em `.work/overclock/docs/superpowers/specs/`.
- **2026-05-19 (dev)** — Esteroidagem: 6 personas existentes ganharam frameworks tecnicos, success metrics, decision matrix. 7 personas novas adicionadas (Adelaide, Tião, Severino, Walter, Adelmo, Tereza, Olegario). Fusao com [agency-agents](https://github.com/msitarzewski/agency-agents) (MIT).
