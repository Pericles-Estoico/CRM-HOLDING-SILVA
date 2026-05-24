# SYSTEM_KNOWLEDGE.md
> Arquivo de estado global do projeto. Deve ser lido PRIMEIRO por qualquer IA ou desenvolvedor ao iniciar uma sessão.
> Atualizar SEMPRE que: mudar de fase, tomar decisão arquitetural, completar uma story, ou encerrar sessão.

---

## META

| Campo | Valor |
|-------|-------|
| **Projeto** | CRM Integrado |
| **Última atualização** | 2026-05-24 |
| **Atualizado por** | Orion (aiox-master) |
| **Sessão** | Setup inicial do projeto |
| **Próxima sessão começa em** | Definição do PRD e criação do backlog |

---

## 1. IDENTIDADE DO PROJETO

**O que é:** CRM Integrado — sistema de gestão de relacionamento com clientes.

**Objetivo:** Construir um CRM completo utilizando o framework AIOX para orquestração de desenvolvimento com AI agents.

**Stack decidida:** Ainda não definida — aguarda análise do PRD e decisão de @architect.

**Repositório:** `C:\Users\finaa\Documents\GitHub\CRM Integrado` (local, sem remote ainda)

---

## 2. ESTADO ATUAL

```
FASE: Setup / Pré-desenvolvimento
STATUS: ✅ Framework instalado | ⏳ PRD pendente de análise | ⏳ Backlog não criado
```

### O que foi feito nesta sessão
- [x] Git inicializado no projeto
- [x] AIOX v5.2.9 clonado de `https://github.com/SynkraAI/aiox-core.git`
- [x] Framework core instalado em `.aiox-core/` (1146 arquivos)
- [x] Claude Code configurado: `.claude/CLAUDE.md` + 12 agentes + 213 tasks
- [x] Estrutura de pastas criada: `docs/stories/`, `docs/prd/`
- [x] `.gitignore` com regras AIOX configurado
- [x] `SYSTEM_KNOWLEDGE.md` criado (este arquivo)

### O que NÃO foi feito ainda
- [ ] Análise do PRD existente (`PRD/Supabase Snippet Cleanup de dados de teste DEF-003.csv`)
- [ ] Definição da stack tecnológica
- [ ] Criação do epic principal
- [ ] Criação das stories
- [ ] Configuração do banco de dados (Supabase?)
- [ ] Remote do repositório no GitHub
- [ ] Configuração de CI/CD

---

## 3. ESTRUTURA DO PROJETO

```
CRM Integrado/
├── SYSTEM_KNOWLEDGE.md          ← VOCÊ ESTÁ AQUI
├── .aiox-core/                  ← Framework AIOX v5.2.9 (não commitar)
│   ├── constitution.md          ← Regras inegociáveis do AIOX
│   ├── development/agents/      ← Definições dos 12 agentes
│   ├── development/tasks/       ← 213 tasks disponíveis
│   └── core/                    ← Módulos do framework
├── .claude/
│   ├── CLAUDE.md                ← Config do Claude Code IDE
│   └── commands/AIOX/           ← Slash commands dos agentes
├── docs/
│   ├── stories/                 ← Stories de desenvolvimento (vazio)
│   └── prd/                     ← PRDs processados (vazio)
├── PRD/
│   └── Supabase Snippet Cleanup de dados de teste DEF-003.csv  ← PRD ORIGINAL
└── .gitignore
```

---

## 4. ARTEFATOS IMPORTANTES

| Artefato | Localização | Status |
|----------|-------------|--------|
| PRD original | `PRD/Supabase Snippet Cleanup de dados de teste DEF-003.csv` | Não analisado |
| Constitution AIOX | `.aiox-core/constitution.md` | Ativo |
| Config do framework | `.aiox-core/core-config.yaml` | Padrão |
| User guide AIOX | `.aiox-core/user-guide.md` | Referência |

---

## 5. DECISÕES TOMADAS

| # | Decisão | Motivo | Quando |
|---|---------|--------|--------|
| 1 | Usar AIOX como framework de desenvolvimento | Orquestração de AI agents para desenvolvimento acelerado | 2026-05-24 |
| 2 | AIOX instalado via git clone (não npm) | Acesso ao código fonte para possível customização | 2026-05-24 |
| 3 | PM tool: local YAML (sem ClickUp/Jira) | Simplicidade no início | 2026-05-24 |

---

## 6. CONTEXTO TÉCNICO DO AIOX

### Agentes Disponíveis
| Agente | Persona | Use quando |
|--------|---------|-----------|
| `@dev` | Dex | Implementar código |
| `@architect` | Aria | Decisões arquiteturais |
| `@pm` | Morgan | Criar epics, PRDs |
| `@po` | Pax | Validar stories, backlog |
| `@sm` | River | Criar stories |
| `@qa` | Quinn | Testes e qualidade |
| `@analyst` | Alex | Pesquisa e análise |
| `@data-engineer` | Dara | Database, schema, migrações |
| `@devops` | Gage | Git push, CI/CD (EXCLUSIVO) |
| `@ux-design-expert` | Uma | UX/UI design |
| `@aiox-master` | Orion | Orquestração geral |

### Workflow Padrão (Story-Driven Development)
```
@pm *create-epic → @sm *draft → @po *validate → @dev implementa → @qa gate → @devops push
```

### Comandos para iniciar sessão
```bash
# Ver estado do projeto
cat SYSTEM_KNOWLEDGE.md

# Ativar agente para análise
# @analyst → analisar PRD
# @pm *create-epic → criar epic principal
# @sm *create-story → criar primeira story
```

---

## 7. BLOQUEADORES / RISCOS

| # | Bloqueador | Impacto | Como resolver |
|---|-----------|---------|---------------|
| 1 | PRD ainda não analisado | Alto — sem PRD processado não há stories | @analyst analisar `PRD/` |
| 2 | Stack não definida | Alto — bloqueia arquitetura | @architect após análise do PRD |
| 3 | Sem repositório remoto | Médio — sem backup/CI | @devops criar repo no GitHub |

---

## 8. PRÓXIMOS PASSOS (em ordem)

1. **Analisar PRD** → `@analyst` ler `PRD/Supabase Snippet Cleanup de dados de teste DEF-003.csv`
2. **Definir stack** → `@architect` com base no PRD
3. **Criar epic principal** → `@pm *create-epic`
4. **Criar stories** → `@sm *draft` para cada feature
5. **Configurar banco** → `@data-engineer` (Supabase?)
6. **Iniciar implementação** → `@dev`

---

## 9. PROTOCOLO DE ATUALIZAÇÃO DESTE ARQUIVO

### Quando atualizar
- Ao iniciar qualquer sessão de trabalho (atualizar "Próxima sessão começa em")
- Ao completar qualquer item da lista "O que foi feito"
- Ao tomar qualquer decisão técnica ou arquitetural
- Ao criar/completar uma story
- Ao encerrar a sessão (atualizar estado atual)

### Como atualizar
1. Editar a seção relevante
2. Atualizar a data e o agente em **META**
3. Mover itens entre "feito" e "pendente" conforme necessário
4. Commitar: `git add SYSTEM_KNOWLEDGE.md && git commit -m "chore: update system knowledge"`

### Regra de ouro
> Se você não atualizou o SYSTEM_KNOWLEDGE.md, a sessão não terminou.

---

*Gerado por Orion (aiox-master) em 2026-05-24*
