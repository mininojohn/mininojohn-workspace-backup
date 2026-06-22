# MAPA — skills/

> O que vive nesta pasta: skills, ou capacidades modulares que o agente usa para tarefas recorrentes. Cada skill é um SOP executável.

## Estrutura

```text
skills/
├── MAPA.md           ← este arquivo
├── _registry.md      ← índice global das skills locais
├── operacional/      ← backup, sync, manutenção e automação
├── planejamento/     ← planejamento e execução
├── starter/          ← wizards do Starter Kit
└── canais/           ← skills ligadas a canais de conversa
```

## Adicionar skill nova

Estrutura mínima:

```text
{nome-skill}/
├── SKILL.md           ← obrigatório
├── references/        ← opcional
└── evals/             ← opcional
```

## Convenção

- Skill operacional → `skills/operacional/{nome}/SKILL.md`.
- Skill de planejamento → `skills/planejamento/{nome}/SKILL.md`.
- Skill de canal → `skills/canais/{nome}/SKILL.md`.
- Atualizar o `_registry.md` global e o registry local da categoria quando instalar, remover ou alterar skill relevante.

## Atualizar este mapa quando

- Adicionar nova categoria, como `content/`, `analytics/` ou `research/`.
- Mudar padrão de organização.

Sem TOOLS.md monolítico. Cada pasta documenta a si mesma.
## Skills operacionais ativas

| Skill | Função | Status |
|---|---|---|
| backup-workspace-github | Backup diário do workspace para GitHub privado | ativo |

