# Templates — `jira-tasks-planner`

Use these fixed templates for every generated file so diffs between versions remain clean and predictable. All filenames are in English; document prose follows `language` in `config.yml` (default: `pt-BR`).

---

## 1. `.jira-tasks-planner/config.yml`

```yaml
project_key: ""          # e.g. IT
board_id: null           # optional numeric board ID
default_jql: ""          # optional; leave empty to require explicit user scope
batch_limit: 5           # ask confirmation above this number of tasks
language: pt-BR          # output prose language
commit: false            # false = add to .git/info/exclude; true = allow git tracking
redaction_rules: []      # optional extra regex patterns to mask
```

---

## 2. `<TASK-KEY>/summary.md`

```markdown
---
task_key: IT-123
jira_issue_id: "10234"
created_at: 2026-12-17T15:47:00-03:00
updated_at: 2026-12-17T15:47:00-03:00
jira_last_updated_at: 2026-12-17T14:20:00-03:00
---

# IT-123 — <Título da Task>

- **Status:** <Status>
- **Sprint:** <Sprint>
- **Responsável:** <Nome ou Não atribuído>
- **Épico pai:** <EPIC-10 — Título ou Nenhum>
- **Link:** <URL do card no Jira>
- **Prontidão (informativo):** <Completa | Parcial — faltando: ...>

## Resumo da Descrição
<Resumo objetivo da demanda.>

## Critérios de Aceite
- [ ] <Critério 1>
- [ ] <Critério 2>

## Subtasks e Vínculos
- **Subtasks:** <lista ou Nenhuma>
- **Bloqueia / Bloqueada por:** <lista ou Nenhum>

## Comentários Relevantes
- **YYYY-MM-DD — <Autor>:** <decisão, resposta ou mudança de escopo>

## Referências Externas
- <Links de Figma, Claude Design, Confluence ou Docs detectados — não acessados automaticamente>

## Pendências de Screenshots
- <Nenhuma | Pendente: adicionar capturas em `screenshots/` (ex.: `01-listing.png`)>

## Perguntas em Aberto (PO / Produto)
- <Pergunta objetiva sobre ambiguidade ou lacuna>
```

---

## 3. `<TASK-KEY>/CURRENT.md`

```markdown
# Plano Atual — IT-123

- **Versão atual:** `002--2026-12-18-1030`
- **Plano:** [plans/002--2026-12-18-1030/plan.md](./plans/002--2026-12-18-1030/plan.md)
- **Análise de Gaps:** [plans/002--2026-12-18-1030/gap-analysis.md](./plans/002--2026-12-18-1030/gap-analysis.md)
- **Mapa de Impacto:** [plans/002--2026-12-18-1030/impact-map.md](./plans/002--2026-12-18-1030/impact-map.md)
- **Riscos e Trade-offs:** [plans/002--2026-12-18-1030/risks.md](./plans/002--2026-12-18-1030/risks.md)
- **Atualizado em:** 2026-12-18T10:30:00-03:00
- **Status Jira vs Plano:** <Sincronizado | Desatualizado (Jira mais recente)>
```

---

## 4. `<TASK-KEY>/meta.json`

```json
{
  "task_key": "IT-123",
  "jira_issue_id": "10234",
  "current_version": "001--2026-12-17-1547",
  "jira_last_updated_at": "2026-12-17T14:20:00-03:00",
  "git_sha": "abc1234",
  "branch": "main",
  "path": null,
  "screenshots_pending": false,
  "screenshots_files": [
    { "name": "01-listing.png", "sha256": "..." }
  ],
  "notes_sha256": null,
  "history": [
    {
      "version": "001--2026-12-17-1547",
      "created_at": "2026-12-17T15:47:00-03:00",
      "jira_last_updated_at": "2026-12-17T14:20:00-03:00",
      "git_sha": "abc1234",
      "path": null,
      "files": {
        "plan.md": "sha256:...",
        "gap-analysis.md": "sha256:...",
        "impact-map.md": "sha256:...",
        "risks.md": "sha256:..."
      }
    }
  ]
}
```

---

## 5. `<TASK-KEY>/plans/NNN--yyyy-mm-dd-hhmm/plan.md`

```markdown
---
task_key: IT-123
version: "001--2026-12-17-1547"
created_at: 2026-12-17T15:47:00-03:00
based_on:
  jira_last_updated_at: 2026-12-17T14:20:00-03:00
  git_sha: abc1234
  branch: main
  path: null
  screenshots: ["01-listing.png"]
  notes_used: false
---

# Plano de Implementação — IT-123 (v001)

## Objetivo Técnico
<Resumo técnico do que será implementado.>

## Mudanças desde a versão NNN
<!-- Obrigatório a partir da versão 002 (substituir NNN pela versão anterior); omitir na 001 -->
- <O que mudou em relação à versão NNN anterior e por quê>

## Prontidão e Insumos (informativo)
- **Critérios de aceite:** <Completos | Parciais | Ausentes>
- **Screenshots / UI:** <Recebidos | Pendentes | Não aplicável>
- **Bloqueios conhecidos:** <Nenhum | Lista>

## Premissas Assumidas
- <Premissa 1 — marcada explicitamente para validação>

## Etapas de Implementação (granularidade de commit/PR)

### Etapa 1 — <Título curto>
- **Escopo:** <O que fazer e arquivos envolvidos>
- **Critério de pronto:** <Como verificar que esta etapa está concluída>

### Etapa 2 — <Título curto>
- **Escopo:** <O que fazer e arquivos envolvidos>
- **Critério de pronto:** <Como verificar que esta etapa está concluída>

## Matriz de Rastreabilidade

| Critério de Aceite | Etapa do Plano | Validação / Teste |
|---|---|---|
| <Critério 1> | Etapa 1 | <Teste unitário / integração / manual> |

## Perguntas em Aberto
- <Dúvidas pendentes para o PO ou time>
```

---

## 6. `<TASK-KEY>/plans/NNN--yyyy-mm-dd-hhmm/gap-analysis.md`

```markdown
# Análise de Gaps — IT-123 (v001)

## Já Existe no Sistema
- `src/example/file.ts:42` (**verificado**) — <Descrição do que pode ser reaproveitado>

## Ainda Não Existe (Gaps)
- <Componente, endpoint, campo de API, integração ou regra ausente>

## Dependências Externas e Bloqueios
- <Outro repositório, serviço, time ou definição de produto>
```

---

## 7. `<TASK-KEY>/plans/NNN--yyyy-mm-dd-hhmm/impact-map.md`

```markdown
# Mapa de Impacto — IT-123 (v001)

## Arquivos Afetados

| Arquivo | Ação | Evidência | Motivo |
|---|---|---|---|
| `src/example/service.ts:15` | Alterar | `verificado` | <Justificativa> |
| `src/example/new-helper.ts` | Criar | `inferido` | <Justificativa> |

## Camadas Impactadas
- <Rotas / Controllers / Services / Repositories / UI / Testes / Migrations / Config>

## Efeitos Colaterais e Pontos de Atenção
- <Chamadores compartilhados, contratos de API, compatibilidade retroativa, tipagens>
```

---

## 8. `<TASK-KEY>/plans/NNN--yyyy-mm-dd-hhmm/risks.md`

```markdown
# Riscos, Possíveis Bugs e Trade-offs — IT-123 (v001)

## Riscos Técnicos e Operacionais
- **<Risco>:** <Impacto> — **Mitigação:** <Ação>

## Possíveis Bugs e Regressões
- **<Cenário de regressão>:** <Como prevenir / testar>

## Trade-offs das Decisões
- **Decisão:** <Escolha feita>
  - **Prós:** <Benefícios>
  - **Contras:** <Limitações aceitas>
```

---

## 9. `<TASK-KEY>/screenshots/_analysis.md`

```markdown
# Cache de Análise de Screenshots — IT-123

## `01-listing.png`
- **sha256:** `<hash>`
- **Analisado em:** `2026-12-17T15:47:00-03:00`
- **Descrição técnica:** <Elementos de UI, campos, estados, ações e diferenças em relação ao sistema atual — sem dados pessoais>
```

---

## 10. `.jira-tasks-planner/INDEX.md`

```markdown
# Jira Tasks Planner — Índice

Atualizado em: 2026-12-17T15:47:00-03:00

## Tasks Planejadas

| Task | Status Jira | Versão Atual | Sincronização | Screenshots | Perguntas Abertas |
|---|---|---|---|---|---|
| [IT-123](./IT-123/CURRENT.md) | To Do | `001--2026-12-17-1547` | Sincronizado | OK | 2 |

## Conflitos Potenciais Entre Tasks
<!-- Gerado cruzando os impact-map.md das versões atuais -->
- `src/shared/orders.ts` — tocado por **IT-123** e **IT-130**. **Sugestão:** executar IT-123 antes de IT-130 para reduzir conflito de merge.
```
