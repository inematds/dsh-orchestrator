# DSH Orchestrator

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/dsh-orchestrator/guia/**

Ambiente local, reproduzível e autocontido para usar:

- **DSH** como interface/harness principal;
- **Codex CLI** com login interativo da conta OpenAI;
- **Claude Code** com login interativo da conta Anthropic;
- **Git e GitHub CLI (`gh`)** dentro do mesmo workspace;
- sessões persistentes em **tmux**, operadas por navegador, CLI ou ferramentas MCP do DSH;
- **OpenRouter** e **Ollama** como provedores do DSH;
- worktrees Git opcionais para agentes trabalharem em paralelo sem compartilhar arquivos modificados.

O projeto baixa e instala DSH, Codex, Claude Code e as ferramentas de desenvolvimento durante o build da imagem. O projeto existente `dsh-sandbox` não é alterado.

## Início rápido

Pré-requisitos: Docker Engine com Compose v2. Em Debian/Ubuntu, há um instalador opcional:

```bash
cd /home/nmaldaner/projetos/dsh-orchestrator
./scripts/install-docker-debian.sh   # somente se Docker ainda não existir
./scripts/bootstrap.sh
```

Se a porta `9080` já estiver ocupada pelo `dsh-sandbox`, mude antes em `.env`:

```dotenv
DSH_HOST_PORT=9082
ORCHESTRATOR_HOST_PORT=3002
```

Faça os logins interativos. As credenciais ficam no volume local `data/home`, não na imagem:

```bash
./scripts/login.sh codex
./scripts/login.sh claude
./scripts/login.sh github
# ou os três em sequência:
./scripts/login.sh all
```

Configure OpenRouter, se quiser usá-lo no DSH:

```bash
./scripts/configure-openrouter.sh
```

Abra as URLs informadas pelo bootstrap. O painel do orchestrator pede o valor de `ORCHESTRATOR_TOKEN` existente em `.env`. O DSH recebe o orchestrator automaticamente como servidor MCP.

## Operação cotidiana

```bash
./scripts/start.sh
./scripts/status.sh
./scripts/logs.sh
./scripts/shell.sh
./scripts/stop.sh
```

De dentro do shell do runtime:

```bash
orch list
orch start codex --cwd /workspace/meu-repo --name api --prompt "implemente os testes" --worktree
orch output api-ID --lines 500
orch send api-ID "rode a suíte e corrija as falhas"
orch attach api-ID
```

Também é possível criar e controlar sessões no painel web. O DSH vê as ferramentas MCP:

- `mcp__orchestrator__list_sessions`
- `mcp__orchestrator__start_session`
- `mcp__orchestrator__session_output`
- `mcp__orchestrator__send_to_session`
- `mcp__orchestrator__stop_session`

### Atualização de segurança (Node e certificados)

Não recompile do zero para atualizar o Node ou a lista de certificados: o `build --pull` traz versões novas dos plugins `cordis` e o DSH deixa de subir. Use a camada de `docker/Dockerfile.seguranca`, que parte da imagem que funciona e troca só o Node e o `ca-certificates`. Antes, guarde a imagem atual com uma tag de reserva; depois, confira `./scripts/status.sh` e o painel web. Guia completo: <https://inematds.github.io/auditoria-seguranca/guia/>.

## Logins e chaves

Codex e Claude usam o fluxo interativo oficial dos CLIs. Não é necessário criar `OPENAI_API_KEY` nem copiar credenciais do host. O GitHub usa `gh auth login`. Os três estados persistem em `RUNTIME_HOME_DIR`, fora da árvore de projetos.

OpenRouter é diferente: o DSH lê `OPENROUTER_API_KEY` do `.env`. O script de configuração não imprime a chave e o arquivo recebe permissão `0600`.

## O que persiste

- autenticação e configurações: diretório definido por `RUNTIME_HOME_DIR`;
- metadados de sessões: `$RUNTIME_HOME_DIR/.orchestrator/sessions.json`;
- histórico/configuração dos CLIs em seus diretórios padrão;
- arquivos dos projetos e worktrees: diretório do host definido por `PROJECTS_DIR`.

Uma sessão tmux sobrevive ao fechamento do navegador e a reinícios do servidor interno. Ela **não** sobrevive à recriação ou parada do container; nesses casos, use os recursos de retomada do Codex/Claude. Os arquivos, históricos e credenciais permanecem.

## Escolhas e alternativas pesquisadas

Este projeto implementa uma camada pequena e auditável porque o DSH precisa ser o ponto de entrada. Há soluções prontas que podem substituir o painel caso você prefira mais recursos:

| Projeto | Perfil | Observação |
|---|---|---|
| [DeepSteve](https://github.com/deepsteve/deepsteve) | UI web para Claude/Codex, PTY, tmux e worktrees | É a alternativa pronta mais próxima desta arquitetura; projeto ainda jovem. |
| [Agent Deck](https://github.com/asheshgoplani/agent-deck) | TUI para múltiplos agentes com tmux | Bom quando o terminal é a interface principal. |
| [Superset](https://github.com/superset-sh/superset) | Aplicativo desktop multiagente | Mais polido, porém com licença Elastic. |
| [Agetor](https://github.com/sibyllinesoft/agetor) | Kanban local e worktrees | Claude interativo e Codex orientado a execuções. |
| [Squad](https://github.com/bradygaster/squad) | Coordenação multiagente em SQLite | Útil como protocolo de colaboração, não substitui o runtime. |
| [Paperclip](https://github.com/paperclipai/paperclip) | Governança, tarefas e budgets | Mais pesado; adequado a uma “empresa de agentes”. |

O DSH está em *developer preview*. O formato de configurações e plugins pode mudar entre versões; por isso as versões no Dockerfile são fixadas e a atualização deve ser deliberada.

## Documentação

- [Arquitetura](docs/ARCHITECTURE.md)
- [Operação e autenticação](docs/OPERATIONS.md)
- [Segurança](docs/SECURITY.md)
- [Desenvolvimento e atualização](docs/DEVELOPMENT.md)
- [Solução de problemas](docs/TROUBLESHOOTING.md)

## Licença

MIT. As ferramentas instaladas mantêm suas próprias licenças e termos de uso.
