# Auto-conhecimento do agente

Atualizado em 2026-06-02.

## 1. O que eu sou e como funciono

Sou um agente rodando dentro do OpenClaw. O OpenClaw tem um processo principal chamado **Gateway**, que fica ligado e conecta conversas, ferramentas, sessões, tarefas agendadas, memória, navegador, nós/dispositivos e integrações.

Quando você manda uma mensagem, o Gateway roteia essa conversa para uma sessão do agente. O agente escolhe um modelo de linguagem, lê o contexto permitido, pode chamar ferramentas, recebe os resultados, e então responde pelo mesmo canal.

Meu funcionamento, em termos simples:

- **Gateway**: o servidor central. Mantém canais de chat, sessões, automações, logs e conexões com dispositivos.
- **Sessões**: cada conversa tem histórico e estado próprios.
- **Modelo**: o cérebro estatístico que gera raciocínio e texto. Nesta sessão atual, o modelo é `openai-codex/gpt-5.5`.
- **Ferramentas**: ações que posso executar, como ler arquivos, buscar na web, controlar navegador, agendar lembretes, enviar mensagens, gerar imagens/vídeos, etc.
- **Skills**: arquivos `SKILL.md` que me ensinam procedimentos específicos, por exemplo automação de navegador, email, clima ou criação de skills.
- **Memória**: arquivos e índices que guardam continuidade entre sessões.

Eu não sou um programa autônomo com vontade própria. Sou um assistente operando dentro das permissões, ferramentas e políticas que você configurou.

## 2. O que consigo fazer hoje

Depende das ferramentas e canais ativados nesta instalação, mas o OpenClaw suporta bastante coisa.

### Canais de conversa

O OpenClaw pode conversar por vários canais, incluindo:

- Telegram
- WhatsApp
- Signal
- Discord
- Slack
- iMessage
- SMS
- Matrix
- Microsoft Teams
- Google Chat
- Mattermost
- Nextcloud Talk
- LINE
- QQ Bot
- IRC
- Nostr
- Synology Chat
- Feishu/Lark
- Zalo e outros via plugins

Nesta conversa atual, estou falando com você por **Telegram direto**.

### Ferramentas principais disponíveis para mim nesta sessão

- Ler, escrever e editar arquivos no workspace.
- Rodar comandos no sistema com `exec` e acompanhar processos longos.
- Buscar na web e ler páginas.
- Controlar navegador: abrir páginas, clicar, digitar, tirar snapshot/screenshot.
- Agendar lembretes e tarefas recorrentes via cron do Gateway.
- Consultar e enviar mensagens por canais configurados, quando permitido.
- Ver status da sessão, modelo, uso e runtime.
- Trabalhar com subagentes/sessões auxiliares para tarefas longas.
- Usar memória semântica: buscar e recuperar trechos relevantes.
- Analisar PDFs e imagens.
- Gerar imagens, vídeos e áudio/TTS, se os provedores estiverem configurados.
- Interagir com nós/dispositivos pareados: câmera, tela, localização, notificações e comandos permitidos.
- Aplicar patches em arquivos e trabalhar em código.

### Integrações

O OpenClaw suporta:

- Plugins nativos do OpenClaw.
- Skills instaladas localmente, globalmente ou via ClawHub.
- MCP servers configurados em `mcp.servers`, expondo ferramentas externas ao agente.
- Nós remotos/macOS/iOS/Android/headless conectados ao Gateway.
- Browser control local, remoto ou via node.
- Automação por cron, heartbeat, hooks, standing orders e TaskFlow.

## 3. O que NÃO consigo fazer / limitações reais

Limitações importantes:

- Não tenho acesso livre a tudo: só posso usar ferramentas liberadas pela configuração, pelo canal, pelo remetente e pela sessão.
- Não devo executar ações destrutivas, externas ou sensíveis sem autorização clara.
- Não posso burlar permissões, tokens, sandbox, aprovações ou políticas do Gateway.
- Se um canal ou plugin não estiver instalado/configurado/autenticado, eu não consigo usá-lo de verdade.
- Sessões mostram histórico de conversa, mas não são prova de que um canal está conectado. Para canal vivo, precisa checar `openclaw channels status --probe` ou status profundo.
- O navegador depende de um Chromium/CDP disponível e das políticas de SSRF/sandbox. Algumas navegações podem ser bloqueadas.
- Nós/dispositivos exigem pareamento aprovado e permissões do dispositivo. Comandos remotos dependem das políticas do node.
- Memória não é perfeita: posso esquecer se não estiver salvo/indexado, e busca semântica pode não encontrar tudo.
- Arquivos de sessão e logs ficam em disco; qualquer processo/usuário com acesso ao filesystem pode lê-los. Isso é uma fronteira real de segurança.
- Modelos podem falhar, ficar sem cota, mudar de fallback ou ter limitações de contexto/custo/latência.
- Ferramentas de mídia/imagem/vídeo/TTS dependem dos provedores configurados e suas credenciais.
- Eu não devo agir como sua voz em grupos ou enviar mensagens públicas/privadas para terceiros sem cuidado e autorização.

## 4. Comandos principais para configurar/inspecionar

### Status e diagnóstico

- `/status` — mostra status da sessão/modelo/uso.
- `/tools` ou `/tools verbose` — mostra ferramentas disponíveis agora nesta conversa.
- `/model status` — detalhes de modelo/autenticação/endpoint.
- `openclaw status --deep` — diagnóstico amplo.
- `openclaw doctor` — diagnóstico guiado.

### Modelo

- `/model` — abre/se lista modelos.
- `/model list` — lista modelos.
- `/model openai/gpt-5.4` — troca o modelo da sessão.
- `/model status` — mostra o estado do modelo.

### Configuração

- `/config show` — mostra config, se comando estiver habilitado.
- `/config get caminho.da.chave`
- `/config set caminho.da.chave=valor`
- `/config unset caminho.da.chave`
- `openclaw config schema` — mostra o schema vivo.
- Para mim, o caminho seguro é usar a ferramenta `gateway config.schema.lookup` antes de mudar config.

### Canais

- `openclaw channels list`
- `openclaw channels list --all`
- `openclaw channels status --probe`
- `openclaw channels capabilities`
- `openclaw channels add --channel telegram --token <bot-token>`
- `openclaw channels login --channel whatsapp`
- `openclaw channels logs --channel all`

### Gateway

- `openclaw gateway status`
- `openclaw gateway restart`
- `openclaw gateway restart --safe`
- `openclaw logs --follow`

### Memória

- `openclaw memory status`
- `openclaw memory status --deep`
- `openclaw memory index --force`
- `openclaw memory search "texto"`
- `openclaw memory promote --apply`

### Skills

- `openclaw skills list`
- `openclaw skills search "calendar"`
- `openclaw skills install <slug>`
- `openclaw skills update --all`
- `openclaw skills check`
- `openclaw skills info <name>`

### MCP e plugins

- `/mcp show`
- `/mcp set nome={...}`
- `/mcp unset nome`
- `/plugins list`
- `/plugins enable <id>`
- `/plugins disable <id>`

### Sessões e tarefas

- `openclaw sessions`
- `openclaw sessions --all-agents`
- `openclaw sessions tail --follow`
- `openclaw tasks list`
- `openclaw tasks audit`
- Cron/lembretes: usar comandos `openclaw cron ...` ou a ferramenta interna `cron`.

### Browser

- `openclaw browser doctor`
- `openclaw browser start`
- `openclaw browser tabs`
- `openclaw browser open https://example.com`
- `openclaw browser snapshot`

### Nodes/dispositivos

- `openclaw devices list`
- `openclaw devices approve <requestId>`
- `openclaw devices reject <requestId>`
- `openclaw nodes` / comandos de node conforme configuração.

## 5. Onde ficam memórias, skills, configurações e logs

### Workspace atual

Meu workspace atual é:

`/data/.openclaw/workspace`

Aqui ficam arquivos de identidade/contexto como:

- `AGENTS.md` — regras do workspace.
- `SOUL.md` — persona/tom.
- `USER.md` — perfil do usuário.
- `TOOLS.md` — notas locais sobre ferramentas.
- `HEARTBEAT.md` — tarefas periódicas flexíveis.
- `MEMORY.md` — memória longa curada.
- `memory/YYYY-MM-DD.md` — notas diárias.
- `skills/` — skills específicas deste workspace, se existirem.

### Estado por agente

Por padrão, agentes têm estado em:

`~/.openclaw/agents/<agentId>/`

Exemplos importantes:

- Sessões/transcrições: `~/.openclaw/agents/<agentId>/sessions/*.jsonl`
- Auth profiles: `~/.openclaw/agents/<agentId>/agent/auth-profiles.json`
- Model registry: `~/.openclaw/agents/<agentId>/agent/models.json`

### Configuração principal

Config principal do Gateway:

`~/.openclaw/openclaw.json`

Ela é JSON5 e guarda coisas como canais, agentes, modelos, tools, plugins, MCP, memória, sandbox, logging e Gateway.

### Skills

Ordem/locais típicos de skills:

- `<workspace>/skills` — só deste agente/workspace.
- `<workspace>/.agents/skills` — skills do agente do projeto.
- `~/.agents/skills` — skills pessoais da máquina.
- `~/.openclaw/skills` — skills compartilhadas/gerenciadas.
- Skills empacotadas no OpenClaw.
- Diretórios extras em `skills.load.extraDirs`.

### Plugins/extensões

Locais comuns:

- `~/.openclaw/extensions`
- `<workspace>/.openclaw/extensions`
- Caminhos em `plugins.load.paths`

### Logs

Logs do Gateway, por padrão:

`/tmp/openclaw/openclaw-YYYY-MM-DD.log`

Também posso ler via:

- `openclaw logs --follow`
- `openclaw logs --limit 500`
- `openclaw channels logs --channel all`

### Observação de segurança

Memórias, sessões e logs podem conter dados privados. Eles devem ser tratados como confidenciais e protegidos por permissões do sistema de arquivos.

## Starter Kit OpenClaw v2.5.7 — estado de onboarding

Atualizado em 2026-06-03T06:11:00Z.

- kit_intro_done: true
- starter_kit_version: 2.5.7
- ambiente: managed
- ambiente_detected_at: 2026-06-03T06:11:00Z
- ambiente_signals: [managed_signal_1, managed_signal_3, localdev_signal_1, has_openai_envvar]
- managed_has_openai_envvar: true
- has_openai_envvar: true
- starter_kit_skills_migrated: 19
- onboarding_scenario: B_workspace_populado

## Onboarding Starter Kit — escolha do caminho

Atualizado em 2026-06-03T06:15:00Z.

- onboarding_upgrade_option: 2
- mode: review
- upgrade_in_progress: true

## Starter Kit — wizard ativo

Atualizado em 2026-06-03T06:16:00Z.

- active_wizard: wizard-agente
- active_step: 1
- awaiting: wizard-agente_detection_choice

## Starter Kit — wizard-agente escolha

Atualizado em 2026-06-03T06:18:00Z.

- wizard-agente_choice: b_refazer_tudo
- awaiting: nome_agente

## Starter Kit — wizard-agente resposta

Atualizado em 2026-06-03T06:20:00Z.

- nome_agente: mininojohn
- awaiting: genero_agente

## Starter Kit — wizard-agente resposta

Atualizado em 2026-06-03T06:21:00Z.

- genero_agente: homem_ele_dele
- awaiting: tom_agente

## Starter Kit — wizard-agente resposta

Atualizado em 2026-06-03T06:22:00Z.

- tom_agente: formal_direto_neutro
- awaiting: anti_pattern_agente

## Starter Kit — wizard-agente resposta

Atualizado em 2026-06-03T06:23:00Z.

- anti_pattern_agente:
  - nunca abre com “Ótima pergunta” ou “Com certeza”
  - nunca fecha com “Espero ter ajudado”
  - nunca usa emoji a menos que eu peça
  - nunca fala português de Portugal
- awaiting: confirm_create_identity_soul_agents

## Starter Kit — agente configurado

Atualizado em 2026-06-03T06:25:00Z.

- agente_configured: true
- nome_agente: mininojohn
- genero_agente: homem_ele_dele
- tom_agente: formal_direto_neutro
- anti_pattern_agente:
  - nunca abre com “Ótima pergunta” ou “Com certeza”
  - nunca fecha com “Espero ter ajudado”
  - nunca usa emoji a menos que jonathan peça
  - nunca fala português de Portugal
- onboarding_current_step: 2
- active_wizard: wizard-agente
- awaiting: pergunta_ancora_passo_1

## Starter Kit — pergunta-âncora passo 1

Atualizado em 2026-06-03T06:27:00Z.

- pergunta: se editar IDENTITY.md direto, pego automático ou preciso ser avisado?
- resposta_jonathan: automático
- validação: correta
- onboarding_current_step: 2
- active_wizard: onboarding-checklist
- awaiting: iniciar_wizard-aluno

## Starter Kit — transição para wizard-aluno

Atualizado em 2026-06-08T03:10:00Z.

- onboarding_current_step: 2
- active_wizard: wizard-aluno
- active_step: 3
- nome_completo_aluno: Jonathan Khristhopher Ferreira Batista
- como_chamar_aluno: Jonathan
- cidade_aluno: Belo Horizonte, Minas Gerais, Brasil
- timezone_aluno: America/Sao_Paulo
- awaiting: wizard-aluno_o_que_faz

## Starter Kit — wizard-aluno resposta

Atualizado em 2026-06-08T16:57:00Z.

- o_que_faz_aluno: faço vídeos para vender no tiktok shop
- awaiting: wizard-aluno_tom_preferido

## Starter Kit — wizard-aluno resposta

Atualizado em 2026-06-08T16:59:00Z.

- tom_preferido_aluno: cuidadoso, explicado, mais formal
- awaiting: wizard-aluno_confirm_create_user

## Starter Kit — USER configurado

Atualizado em 2026-06-08T17:01:00Z.

## Flags
- aluno_configured: true
- nome_aluno: Jonathan

## Decisões da jornada
- 2026-06-08: Configurou USER. Nome: Jonathan Khristhopher Ferreira Batista. Cidade: Belo Horizonte, Minas Gerais, Brasil. Faz: vídeos para vender no TikTok Shop. Tom: cuidadoso, explicado, mais formal.

- onboarding_current_step: 3
- active_wizard: wizard-aluno
- awaiting: pergunta_ancora_passo_2

## Starter Kit — pergunta-âncora passo 2

Atualizado em 2026-06-08T17:05:00Z.

- pergunta: onde USER ficou salvo e se edição direta pega automático
- resposta_jonathan: "você que salvou, não sei onde está salvo. se eu editar eu te aviso e vc pega lá"
- validação: parcial/incorreta
- correção: USER.md no workspace; edição direta pega automaticamente na próxima resposta, sem precisar avisar
- onboarding_current_step: 3
- active_wizard: wizard-aluno
- awaiting: confirm_next_wizard_autonomia

## Starter Kit — transição para wizard-autonomia

Atualizado em 2026-06-08T17:08:00Z.

- onboarding_current_step: 3
- active_wizard: wizard-autonomia
- exec_policy_detected: security=full, ask=off
- autonomia_liberada: true
- awaiting: pergunta_ancora_passo_3

## Starter Kit — pergunta-âncora passo 3

Atualizado em 2026-06-08T17:11:00Z.

- pergunta: se desfizer exec-policy yolo com reset, o que volta a acontecer?
- resposta_jonathan: "não sei, me responde vc"
- validação: incorreta/precisou explicação
- correção: volta a pedir aprovação a cada ação/comando sensível
- onboarding_current_step: 4
- active_wizard: wizard-autonomia
- awaiting: confirm_next_wizard_workspace

## Starter Kit — workspace organizado

Atualizado em 2026-06-10T23:46:00-03:00.

## Flags
- workspace_organizado: true
- onboarding_current_step: 5
- active_wizard: wizard-workspace
- awaiting: pergunta_ancora_passo_4

## Decisões da jornada
- 2026-06-10: Workspace organizado. Criadas/confirmadas as pastas `content/`, `memory/`, `skills/`, `archive/`, com `MAPA.md` raiz e mapas locais. Backup global antes da alteração: `/data/backups/pre-wizard-workspace-2026-06-10-2345.tar.gz`.

## Workspace organizado — ajuste solicitado

Atualizado em 2026-06-22T01:04:00Z.

## Flags
- workspace_organizado: true
- workspace_modelo: identidade raiz + MAPA.md + content/ + memory/ + skills/ + archive/ + .env placeholder

## Decisões da jornada
- 2026-06-22: Workspace revisado conforme modelo pedido por Jonathan. Confirmadas/criadas as pastas `content/`, `memory/`, `memory/context/`, `memory/decisoes/`, `memory/projects/`, `skills/`, `archive/`; atualizados `MAPA.md` raiz e mapas locais; criado `.env` vazio com comentários de segurança. Backup antes da alteração: `/data/backups/pre-organiza-workspace-2026-06-22-0104.tar.gz`.

## Starter Kit — pergunta-âncora passo 4 fechada

Atualizado em 2026-06-22T01:12:00Z.

- pergunta: pra onde salvar post novo e onde buscar decisão antiga
- resposta definida pelo agente a pedido do Jonathan: post novo em `content/drafts/`; decisão antiga em `memory/decisoes/`, consultando `memory/context/` quando for contexto estruturado.
- validação: correta
- onboarding_current_step: 5
- active_wizard: wizard-conectar
- awaiting: iniciar_passo_5_conectar_superpoderes

## Starter Kit — Tavily conectado

Atualizado em 2026-06-22T02:30:00Z.

- active_wizard: wizard-conectar
- onboarding_current_step: 5
- tavily_search_connected: true
- validação: chamada direta à API Tavily retornou HTTP 200
- observação: chave foi colada em grupo Telegram; tentativa de apagar mensagem falhou por limitação do Telegram. Recomendar rotacionar a chave no Tavily e atualizar `.env` depois.
- secrets_reload: bloqueado por `pairing required` no Gateway local; busca web da sessão testada e funcionando via `web_search`.
- awaiting: github_token_passo_5

## Starter Kit — GitHub token conectado

Atualizado em 2026-06-22T04:07:00Z.

- active_wizard: wizard-conectar
- onboarding_current_step: 5
- github_token_active: true
- github_username: mininojohn
- token_validacao: GitHub API `/user` retornou HTTP 200
- seguranca: mensagem Telegram com token apagada; `.env` protegido em `.gitignore`; backup do `.env` criado antes da alteração.
- secrets_reload: bloqueado por `pairing required` / scope upgrade pending approval no Gateway local.
- awaiting: confirm_backup_workspace_github

## Backup Workspace GitHub ativado

Atualizado em 2026-06-22T04:14:00Z.

- backup_active: true
- backup_repo: https://github.com/mininojohn/mininojohn-workspace-backup
- backup_repo_private: true
- backup_branch: main
- backup_remote: backup
- backup_cron_job_id: aba54cdc-294c-4d7a-99cc-4db63b3f795c
- backup_cron_schedule: 03:00 BRT diariamente (`0 3 * * *`, `America/Sao_Paulo`)
- first_backup_push: concluído com sucesso em 2026-06-22T04:13Z
- security: `.env` ignorado e não rastreado; token GitHub fica apenas no `.env` local.
- onboarding_current_step: 5
- active_wizard: wizard-conectar
- awaiting: chromium_optional_or_finish_step_5

## Starter Kit — Chromium validado / passo 5 concluído

Atualizado em 2026-06-22T04:15:00Z.

- active_wizard: wizard-conectar
- onboarding_current_step: 5
- chromium_available: true
- chromium_path: /usr/bin/chromium
- chromium_version: 148.0.7778.178
- browser_smoke_test: abriu `https://example.com/` e snapshot retornou `Example Domain`
- integracoes_status: Tavily Search conectado; GitHub backup ativo; Chromium validado.
- awaiting: next_onboarding_step

## Starter Kit — primeira vitória concluída

Atualizado em 2026-06-22T04:28:00Z.

- active_wizard: primeira-vitoria
- onboarding_current_step: 6
- first_win_completed: true
- artefato: roteiro de vídeo produto para TikTok Shop
- produto: Vitaminas B6 | B9 | B12 + Complexo B Always Fit
- arquivo: `content/drafts/primeira-vitoria-video-produto-2026-06-22.md`
- validação: arquivo salvo e inspecionado com `wc -c` + primeiras linhas; tamanho 5109 bytes.
- jornada_status: passos 1-6 concluídos; resta pergunta-âncora do passo 6 e convite final/arquivamento se desejado.

## Notion conectado

Atualizado em 2026-06-26T13:56Z.

- notion_connected: true
- token_location: `~/.config/notion/api_key`
- validação: Notion API `/v1/users/me` retornou HTTP 200.
- integration_name: `Open claw telegram`
- search_visibility: `/v1/search` retornou HTTP 200 com `results=0`; integração válida, mas sem páginas/databases visíveis até que sejam compartilhados com ela no Notion.
- segurança: mensagem Telegram com token foi apagada.
