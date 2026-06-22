# MAPA — memory/

> O que vive nesta pasta: tudo que o agente precisa lembrar entre sessões: decisões, pendências, daily notes, contexto, pessoas, negócios e projetos.

## Estrutura

```text
memory/
├── MAPA.md          ← este arquivo
├── 2026-05-02.md    ← exemplo de daily note solta na raiz (padrão OpenClaw)
├── context/         ← pessoas, negócios, decisões e contexto estruturado
├── decisoes/        ← decisões importantes, de preferência por mês
└── projects/        ← projetos ativos, um arquivo por projeto
```

## Convenção de nomes

- `{YYYY-MM-DD}.md` — daily note solta na raiz da pasta, no padrão OpenClaw.
- `decisoes/{YYYY-MM}.md` — decisões cronológicas, append-only.
- `context/{tema-curto}.md` — contexto durável sobre pessoas, negócios, preferências ou decisões estruturadas.
- `projects/{nome-curto}.md` — um arquivo por projeto ativo.

## Atualizar este mapa quando

- Adicionar `pendencias.md`.
- Adicionar `people/`.
- Adicionar `business/`.
- Criar nova categoria de memória recorrente.

Sem TOOLS.md monolítico. Cada pasta documenta a si mesma.
