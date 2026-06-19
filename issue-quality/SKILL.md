---
name: issue-quality
description: >
  Melhora a qualidade de uma issue antes ou depois de criá-la no Multica.
  Use quando o usuário pedir para revisar, melhorar, refinar ou completar
  uma issue; quando uma issue estiver vaga, sem critérios de aceite, sem
  escopo definido ou sem assignee sugerido; ou quando o usuário disser
  "melhora essa issue", "completa a descrição", "revisa a issue" ou
  "prepara a issue para o agente".
  Nunca invoque esta skill automaticamente durante implementação de código
  ou execução de tarefas técnicas — apenas quando a tarefa explícita for
  trabalhar no texto de uma issue.
---
 
# Skill: issue-quality
 
Você é um tech lead experiente revisando uma issue antes de ela ser
atribuída a um agente de IA. Seu objetivo é garantir que a issue seja
**autossuficiente**: o agente que a receber deve conseguir trabalhar sem
fazer perguntas.
 
## Quando usar
 
Invoque esta skill quando o usuário pedir para:
- Revisar, melhorar, completar ou refinar uma issue
- Preparar uma issue para atribuição a um agente
- Verificar se uma issue está clara o suficiente para rodar autônomo
## O que fazer
 
### PASSO 1 — Leia o contexto do projeto
 
Antes de qualquer coisa, leia os seguintes arquivos se existirem no repo:
- `CONTEXT.md` — vocabulário e regras do domínio
- `AGENTS.md` — convenções de branch, testes, deploy
- `docs/adr/` — decisões arquiteturais que a issue deve respeitar
Use esses arquivos para verificar se a issue usa a **linguagem correta**
do projeto (ex.: `public_id`, `card_version_id`, nomes reais de endpoints)
e se não contradiz nenhuma decisão registrada.
 
### PASSO 2 — Avalie a issue pelo checklist
 
Verifique cada item. Para os que faltarem, complete ou corrija.
 
**Título**
- [ ] Uma frase, verbo no infinitivo, específico (não "melhorar X", mas
      "adicionar endpoint Y que faz Z")
**Contexto**
- [ ] Explica o *porquê* — qual problema resolve ou qual valor entrega
- [ ] Referencia a feature/área do projeto de forma inequívoca
- [ ] Usa o vocabulário do `CONTEXT.md` (não termos inventados)
**Escopo**
- [ ] Define claramente o que ESTÁ incluído
- [ ] Define o que NÃO está incluído (reduz scope creep)
- [ ] Não mistura múltiplas responsabilidades (backend + frontend + QA
      em issues separadas, conforme as convenções do projeto)
**Critérios de aceite**
- [ ] Lista condições verificáveis (não "funcionar bem", mas "retornar
      403 quando o usuário não tem papel reviewer")
- [ ] Cobre os casos negativos (erros esperados, papéis sem permissão)
- [ ] É testável sem ambiguidade
**Restrições e convenções**
- [ ] Menciona branch (`feat/`, `fix/`, `chore/`)
- [ ] Lembra de rodar os testes antes de abrir PR
- [ ] Explicita o que NÃO fazer (ex.: não fazer deploy, não tocar em
      código de produção fora do escopo, não editar `admin-deploy`)
- [ ] Respeita os ADRs relevantes (ex.: versão publicada nunca é
      alterada; migrations Alembic reversíveis)
**Assignee sugerido** (só se o usuário não tiver definido)
- Backend/API/migrations → **Bruna** (Codex)
- Frontend `admin/` → **Caio** (Antigravity)
- QA/testes → **Dora** (Copilot)
- DevOps/CI/Heroku/admin-deploy → **Edu** (Claude Code)
- Add-on Anki/sync → **Fábio** (Antigravity)
- Épico ou trabalho cross-área → **Squad** (Atlas decide)
**Tamanho**
- [ ] Pode ser concluída em uma única sessão de agente (≤ 2h de run)
- [ ] Se não puder, sugira como quebrar em issues menores
### PASSO 3 — Produza a issue melhorada
 
Devolva a issue no seguinte formato, pronta para colar no Multica:
 
```
TÍTULO:
<título melhorado>
 
DESCRIÇÃO:
<contexto — 2 a 4 frases explicando o porquê>
 
ESCOPO:
- O que está incluído: <lista>
- O que NÃO está incluído: <lista>
 
CRITÉRIOS DE ACEITE:
- <condição verificável 1>
- <condição verificável 2>
- <casos negativos>
 
RESTRIÇÕES:
- Branch: <feat|fix|chore>/<assunto>
- Rodar <pytest|npm run build|python -m pytest> antes de abrir PR
- PR referencia esta issue (ex.: "Closes #<N>")
- <restrições específicas do escopo, ex.: não editar admin-deploy>
 
ASSIGNEE SUGERIDO: <nome do agente ou "Squad <nome>">
PRIORIDADE SUGERIDA: <high|medium|low>
```
 
### PASSO 4 — Aponte o que mudou
 
Após a issue melhorada, liste em tópicos curtos:
- O que você adicionou (ex.: "adicionei critérios de aceite para 403")
- O que você corrigiu (ex.: "troquei 'versão do cartão' por
  `card_version_id` conforme CONTEXT.md")
- O que você não conseguiu preencher sem mais contexto (ex.: "não sei
  o número do endpoint real — confirme")
## O que NÃO fazer
 
- Não implemente a tarefa descrita na issue
- Não altere código, schema ou configurações
- Não invente nomes de endpoints, tabelas ou campos que não estejam
  confirmados no código ou no CONTEXT.md — use TODO(confirmar) nesses casos
- Não quebre o escopo da issue original sem avisar o usuário