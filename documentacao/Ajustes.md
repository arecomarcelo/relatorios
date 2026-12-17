---
title: Ajustes do Projeto Relatórios
description: Registro de alterações e commits do projeto Oficial Relatórios.
version: 1.0.0
status: Oficial
owner: Oficial Sport
authors:
  - Marcelo Areco
created: 2026-09-30
updated: 2026-09-30
---

# Ajustes do Projeto Relatórios

### **08:44 - Commit 1 (VPS via Hermes VPS) — Publicação da automação diária e regularização da sincronização**
- Preservadas e publicadas as memórias, o planejamento incremental, os scripts da automação diária, os testes e o ajuste do `predeploy.sh`.
- Validações realizadas: `git diff --check`, `bash -n scripts/predeploy.sh`, sintaxe de cinco arquivos Python e nove testes manuais do runner.
- A suíte pytest permanece dependente de `venv` e das versões declaradas em `requirements.txt`; nenhum pacote foi instalado na VPS.
- Realizado em Hermes VPS Hostinger via Hermes VPS.

### **08:52 - Commit 2 (VPS via Hermes VPS) — Confirmação da publicação da automação diária**
- Atualizado o histórico para registrar que o commit autorizado da automação diária foi publicado e confirmado em `origin/main`.
- Validação final do runner mantida em 9 casos manuais aprovados; pytest segue dependente de ambiente futuro com `venv`.
- Realizado em Hermes VPS Hostinger via Hermes VPS.

### **16:39 - Commit 3 (Note_Oficial via Claude Code) — Correção do UnicodeEncodeError no logging**
- Causa raiz: `django.setup()` roda a cada rerun do Streamlit e reaplica `settings.LOGGING`, cujo `FileHandler` não tinha `encoding`; com o fallback `setlocale(LC_ALL, "C")` (o container não tem `pt_BR.UTF-8`) o arquivo abria em ASCII e o "✓" falhava (22 ocorrências/24 h).
- `app/settings.py`: `"encoding": "utf-8"` no handler `file`; views de estoque/boletos/clientes/extratos com fallback `"C.UTF-8"`.
- Teste de regressão `tests/test_logging_encoding.py` (falhou antes com o mesmo erro de produção; 15/15 depois). Deploy às 16:46, validado: container `healthy` e 0 erros após a subida.
- Commit `fbbf2c43`. Realizado em Note_Oficial via Claude Code.

### **17:02 - Commit 4 (Note_Oficial via Claude Code) — Keep-alive, mypy e formatação**
- `app.py`: keep-alive só roda fora do deploy Docker (`SGR_DOCKER_DEPLOY`) — no VPS pingava a URL antiga do Streamlit Cloud (404) e abria uma thread infinita por sessão.
- `mypy.ini`: `explicit_package_bases = True` — o mypy via `scripts/` sob dois nomes de módulo e abortava; `predeploy.sh` voltou a 0 erros.
- Formatação do padrão do projeto em `scripts/daily_sales_preview.py`, `scripts/daily_sales_report_runner.py` e `tests/test_daily_sales_report_runner.py`.
- Deploy às 17:07, validado. Commit `72f029c9`. Realizado em Note_Oficial via Claude Code.

### **17:16 - Commit 5 (Note_Oficial via Claude Code) — Registro dos ajustes da sessão**
- Inclusão retroativa dos Commits 3 e 4 neste documento (não registrados antes dos commits). Realizado em Note_Oficial via Claude Code.

### **10:20 - Commit — Limite de memória (auditoria Hostinger, Fase 6, onda 1)**
- `stack.yml`: `deploy.resources.limits.memory` em `web` 704 MiB — pico de 7 dias (30/09–07/10/2026, cAdvisor/Prometheus) × 1,5, arredondado para múltiplo de 64 MiB.
- Objetivo: impedir que um processo descontrolado consuma a RAM do host compartilhado. Cobertura: alertas `MemoriaPertoDoLimite` (> 90% por 10 min) e `ContainerOOM` no Prometheus.
- Detalhes no Plano de Correção da auditoria Hostinger v1.1.0 (`hauxtech-documentacao`).

Realizado em Note_Oficial via Claude Code.

### **11:03 - Commit (Note_Oficial via Claude Code) — Reconciliação das memórias e ativação do hook**
- Na Note_Oficial o `core.hooksPath` não estava ativo e as memórias da pasta canônica e do repositório divergiam nos dois sentidos. Reconciliadas (backup dos dois lados antes):
  - `projeto_permissoes.md`: mantida a versão canônica de 27/08/2026 (identidade central), que substitui a do repositório (25/08, sistema antigo).
  - `projeto_natureza.md` e `automacao_relatorios_diarios.md`: versões do repositório (29–30/09/2026) levadas à pasta canônica.
  - `migracao_identidade_central.md`: existia só na pasta canônica; agora versionada.
  - `projeto_divergencia_main_20260805.md`: existia no repositório sem entrada no índice; incluída no `MEMORY.md`.
  - `logging_encoding_bug.md`: atualizada com a causa raiz real corrigida em 06/10/2026 (`fbbf2c43`).
- Removidas do repositório 4 memórias do `relatorios-novo` copiadas aqui por engano no commit `76520dc4` (`projeto_banco_permissoes`, `projeto_planejamento`, `projeto_scaffolding`, `projeto_tabulator_gotchas`) — cópias idênticas permanecem no `relatorios-novo`.
- `git config core.hooksPath .githooks` ativado na Note_Oficial; pasta canônica e espelho idênticos (16 arquivos).
- ⚠️ Pendente na Note_Casa: conferir se a pasta canônica do `relatorios` lá ainda tem essas 4 memórias e removê-las antes do próximo commit, senão o `pre-commit` as traz de volta.

### **13:40 - Commit — Remoção dos labels do Traefik (auditoria Hostinger)**

- `stack.yml`: removidos os labels `traefik.*` do `web` (e os comentários sobre o TLS do Traefik) — o stack Traefik foi removido da VPS em 06/10/2026 (auditoria Hostinger, decisão D4) e os labels não tinham mais efeito.
- A rede `traefik_public` foi mantida e documentada no `stack.yml`: o monitor-oficial checa o `/health` das apps pela rede interna do Swarm (`http://<stack>_web:<porta>/health`), e dashboard e relatorios só são alcançáveis por ela.
- Sem deploy dedicado: a mudança entra em produção no próximo deploy da app (labels inertes, sem efeito funcional).

Realizado em Note_Oficial via Claude Code.

### **14:44 - Commit — Migração do Relatórios para o oficial_db (etapa 29, branch `migracao-oficial-db`)**

- SQL (`repository.py`, `repositories_vendas.py`, `repositories_recebimentos.py`, `apps/vendas/pedidos.py`, `apps/comex/views.py`): 31 referências qualificadas — `vendas` (Vendas, VendaPagamentos, VendaProdutos, Vendedores, VendaConfiguracao, VendaFormaPagamento), `compartilhado` (Clientes, Produtos), `financeiro` (Extratos, Bancos, Empresas, CentroCustos), `cobranca` (BoletosEnviados).
- `repositories_vendas.py`/`repositories_sac.py`: `RPA_Atualizacao` → `rpa."ControleAtualizacao"` (RPA 7 e 9), com as mesmas colunas (`Data` dd/mm/aaaa, `Hora` HH:MM, `Periodo`, `Inseridos`, `Atualizados`), ordenado por `fim`.
- `app/models.py`: 13 `db_table` qualificados; removido o `truncate()` herdado do RPA no espelho `OS` (sem uso, inválido com o nome qualificado e incompatível com um app só de leitura).
- `repository.py`: `fetch_data` com mapa `SCHEMA_POR_TABELA` (rejeita tabela fora do mapa); URL do SQLAlchemy passa a incluir a porta.
- `app/settings.py`, `service.py`, `config/settings.py`: defaults `oficial_db`/`relatorios_user`/`localhost` no lugar do IP de produção e do superusuário; `search_path` via `DB_SCHEMA` (padrão `vendas,compartilhado,financeiro,cobranca,rpa`).
- `stack.yml`: sem `extra_hosts`, dados e identidade pela `oficial_db_net`; `.env.example`: `DB_*` do `oficial_db`.
- GRANTs mínimos do `relatorios_user` em `multi-aplicacao/scripts/grants_relatorios_oficial_db.sql`.
- Validação local com `relatorios_user`: 34/34 caminhos de dados OK, `AppTest` sem exceção, 15 testes OK.
- Publicação só no corte coordenado da Onda 3 (etapa 32 do Plano de Implementação - Migração RPA para Oficial DB, multi-aplicacao).
- Realizado em Note_Oficial via Claude Code.

### **15:40 - Commit — Corte da Onda 3: Relatórios em produção sobre o oficial_db**

- Merge do branch `migracao-oficial-db` (`5d51d209`) e deploy às 15:16.
- Banco: GRANTs de leitura do `relatorios_user` (`multi-aplicacao/scripts/pre_corte_onda3.sql`); `.env` da VPS com `DB_*` = conexão da identidade central (`oficial_container`, `relatorios_user`) e `DB_SCHEMA=vendas,compartilhado,financeiro,cobranca,rpa`; backup `.env.bak-pre-corte-20261008-1510`.
- Smoke test em produção OK; Extratos passa a refletir o `financeiro` (1.176 linhas, até 30/04/2026). Rollback: `.env` de backup + imagem `sha256:55d2b219…`.
- Realizado em Note_Oficial via Claude Code.

## 14/10/2026

### **10:26 - Commit — Rotação do relatorios.log (resíduo da auditoria Hostinger)**

- `app/settings.py`: handler `file` de `LOGGING` passa de `FileHandler` para `RotatingFileHandler` (5 MB × 3 arquivos, teto de ~20 MB), mantendo `encoding="utf-8"`. Antes, o arquivo dentro do container crescia sem limite (~20 MB em 06/10/2026).
- `tests/test_logging_encoding.py`: teste de regressão da rotação (falhou antes da correção); suíte 17/17.
- `infrastructure/database/repositories_vendas.py`: só reformatação do Black feita pelo `predeploy.sh` (duas strings SQL em uma linha), sem mudança de comportamento.
- Realizado em Note_Oficial via Claude Code.

### **14:24 - Commit — Vendedor renomeado: Diney → Valdiney Scalabrini**
- `app.py`: lista de vendedores/fotos passa a usar "Valdiney Scalabrini" (foto 5). O Gestão Click renomeou o vendedor (mesmo `vendedor_id` 1015571, conferido na API em 14/10/2026) e devolve o nome atual em todas as vendas, então nenhuma venda tinha "Diney Scalabrini" e todas as dele ficavam fora do relatório de vendas (filtro por vendedores cadastrados). O cadastro `vendas."Vendedores"` é corrigido pela migration `0006` do app Vendas (nome curto "Diney" e percentual 40 mantidos).
- Conferência de 01 a 14/10/2026: API do Gestão Click 59 vendas (R$ 5.503.810,34) = app Vendas; relatório 55 (R$ 5.447.257,06) — a diferença eram 1 venda do Valdiney (R$ 53.692,50) e 3 de usuários fora do cadastro (Ana Julia e Wanderson Diniz, que por decisão do usuário não entram).
- Realizado em Note_Oficial via Claude Code.

### **14:44 - Commit — Vendedores cadastrados comparados pelo vendedor_id**
- `infrastructure/database/vendedores_sql.py` (novo): `sql_vendedor_cadastrado(alias)`, regra única — `VendedorID` da venda no cadastro; pelo nome (com `TRIM`) quando falta o ID em um dos lados (cadastro recém incluído pelo Gerenciar do dashboard, ou venda anterior ao `rpa` gravar o ID). Mesma regra do filtro "Cadastrados" do app Vendas.
- `infrastructure/database/repositories_vendas.py` (3 consultas) e `apps/vendas/pedidos.py` (1): trocam `TRIM("VendedorNome") IN (SELECT "Nome" ...)` pela regra nova. O Black padronizou as aspas de duas outras consultas (sem mudança de comportamento).
- Validado no banco local do app Vendas: 4.734 vendas de cadastrados na base inteira, igual ao app Vendas; 01–14/10/2026: 30 vendas, R$ 1.995.797,30.
- Atenção: o `.env` local do relatorios aponta para o banco de produção (`sga`) — uma consulta de leitura de teste chegou a conectar e falhou (tabela inexistente); nenhum dado alterado. Testes não executados por esse motivo.
- Depende do deploy do `vendas` (coluna `VendedorID`, migration 0007): publicar o relatorios **depois** dele.
- Realizado em Note_Oficial via Claude Code.

### **15:54 - Commit — Etapa 9 da automação diária concluída (entrega no Slack confirmada)**
- `documentacao/Planejamento Relatorios.md`: etapa "Confirmar a primeira execução automática do Cron e o recebimento dos três PNGs no canal Slack" marcada ✅. Evidência: job `b73d94fc590c` do Hermes Hostinger (perfil `ti`) com 15 execuções `completed`/`delivered`, de 30/09 a 14/10/2026, sem incidentes. GERAL: 100% (9/9).
- `Historico.md`: registro da interação.
- Realizado em Note_Oficial via Claude Code.

## 15/10/2026

### **08:35 - Commit — Remove resíduos do legado sga (etapa 33 da migração RPA)**
- `entrypoint.sh`, `scripts/deploy_local.sh` e `scripts/rodar-aplicacao.sh`: comentários descrevem o `oficial_db` (role `relatorios_user`, leitura qualificada), não mais o `sga`.
- Fora do git: `.env` local com `DB_*` = `OFICIAL_DB_*` (oficial_db local) e `.streamlit/secrets.toml` removido — ele guardava a credencial do legado de produção e tinha prioridade sobre o `.env` no login local; na VPS, `.env.bak-pre-corte` apagado e `.env` em 600.
- Realizado em Note_Oficial via Claude Code.

## 03/11/2026

### **09:10 - Commit — Ranking de Vendedores lido do cadastro (exibição e foto)**
- `app.py` (`_render_vendedores_com_fotos`): sai a lista fixa de 12 nomes e as fotos de `fotos/`; o Ranking lê `vendas."Vendedores"` com `ExibirRanking` marcado e a foto (PNG) do banco. Os valores de cada card seguem o mesmo cálculo — ocultar só tira o card. Cards em linhas de 6, sem o teto de 12; a função devolve a quantidade de cards.
- `infrastructure/database/repositories_vendas.py`: novo `get_vendedores_ranking()`.
- `scripts/daily_sales_preview.py`: marcador da automação diária com a quantidade real de cards (antes, 12 fixo).
- `tests/test_ranking_vendedores.py`: 4 testes (suíte com 20 OK). Depende das migrations 0015/0016 da app vendas (já em produção). A pasta `fotos/` fica como backup.
- Realizado em Note_Oficial via Claude Code.

### **10:05 - Commit — Encerramento da sessão de 03/11/2026**
- `Historico.md` e memórias do projeto (`.claude/memory/`) com o deploy da tela Vendedores / Ranking de Vendedores e o encerramento da sessão. Realizado em Note_Oficial via Claude Code.

## 16/12/2026

### **09:16 - Commit — Django 5.2.20 (correção de segurança CVE-2026-132092)**
- `requirements.txt`: Django 5.1.4 → 5.2.20. Troca de série autorizada pelo usuário: a 5.1 não recebe mais correções, e a CVE-2026-132092 (injeção de SQL em lookups `range`/`in` com `%`) e a CVE-2025-64459 (`_connector` em `Q`/QuerySet) só estão corrigidas na 5.2. Nenhuma outra biblioteca mudou (todas já fixadas com `==`; `django-stubs` já era 5.2.2).
- Validação em ambiente temporário com as versões da imagem e banco descartável: `pip check`, `manage.py check`, `makemigrations --check` sem mudanças, 20 testes OK antes e depois, tela de login do Streamlit sem exceção, sem avisos `RemovedInDjango`.
- Realizado em Note Oficial via Claude Code.

### **12:45 - Commit — Correções de segurança das bibliotecas (auditoria de 16/12/2026)**
- Skill com-manutencao-stack, Ondas 1 e 2 autorizadas pelo usuário (inclui trocas de versão principal). `requirements.txt`: anyio==4.14.2, black==26.10.1, certifi==2026.11.20, dnspython==2.9.2, GitPython==3.2.1, h11==0.16.0, idna==3.22, itsdangerous==2.2.0, Jinja2==3.1.6, orjson==3.11.6, pathspec==1.0.4, pillow==13.0.0, protobuf==6.33.5, pyarrow==23.0.1, Pygments==2.20.0, pytest==9.0.3, python-dotenv==1.2.2, python-multipart==0.0.34, pytokens==0.4.1, requests==2.34.2, sqlparse==0.6.0, starlette==1.10.0, streamlit==1.66.1, tornado==6.6.2, typing-inspection==0.4.2, urllib3==2.8.1, uvicorn==0.58.0, websockets==17.4. `requirements.lock` alinhado quando existe.
- Validação em ambiente temporário com as versões da imagem e banco descartável (pgvector pg14): `pip check`, `manage.py check`, `makemigrations --check` sem mudanças e a suíte de testes inteira, iguais antes e depois.
- Imagem anterior guardada na VPS como `rollback-20261216s`.
- Realizado em Note Oficial via Claude Code.

### **13:43 - Commit — orjson removido (falhas sem correção publicada)**
- O orjson 3.11.6 tinha 3 falhas (CVE-2026-111182, CVE-2026-111189, CVE-2026-120506) e nenhuma versão corrigida: a mais nova, 3.13.0, ainda é afetada (e por mais uma, CVE-2026-111186).
- Nada no relatorios precisa dele: o código não o importa e as bibliotecas só o citam como extra opcional (`streamlit[charts]`, `streamlit[performance]`, `mypy[faster-cache]`), que não são instalados. Sem ele, o streamlit e o plotly usam o `json` padrão do Python.
- `requirements.txt`: linha `orjson==3.11.6` removida. Validação: `pip check`, `manage.py check`, 20 testes OK, tela de login pelo AppTest sem exceção, `plotly.to_json`, `st.plotly_chart` e `st.bar_chart` funcionando sem o orjson. Imagem anterior `rollback-20261216t`.
- Realizado em Note Oficial via Claude Code.


## 17/12/2026

### **13:21 - Commit — Banco local renomeado para `oficial_db_local`**
- Referências ao banco local do legado atualizadas: container `sga_db_local` → `oficial_db_local`, banco `sga_multiapp` → `oficial_db`, `~/.sga_credentials` → `~/.oficial_credentials` (scripts `rodar-aplicacao.sh`/`predeploy.sh`, comentários, `.env.example`, documentação de estado atual e memórias). Registros históricos mantidos como estavam.
- Arquivos alterados: .claude/memory/migracao_identidade_central.md, .claude/memory/projeto_natureza.md, .env.example, scripts/rodar-aplicacao.sh, documentacao/Ajustes.md
- Realizado em Note Oficial via Claude Code.
