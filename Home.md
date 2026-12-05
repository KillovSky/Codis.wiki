# Documentação do Codis

Documentação do Codis · Caelus (v<!--v-->1.1.1<!--/v-->). Os arquivos desta pasta alimentam a GitHub Wiki e o [site](https://killovsky.github.io/Codis/). CHANGELOG, ROADMAP, CONTRIBUTING e SECURITY ficam na raiz do repositório.

## Começando

| | Documento | Conteúdo |
| --- | --- | --- |
| | [Primeiros Passos](primeiros-passos) | Instalação, requisitos, execução, wizard inicial |
| 🖥️ | [Interface](interface) | Layout geral: Activity Bar, Sidebar, painéis, barra de status |
| | [Previews](previews) | Tour visual: capturas do editor por dentro, painel por painel |
| ⌨️ | [Atalhos](atalhos) | Referência completa de todos os atalhos e cheat sheet |
| | [Configurações](configuracoes) | As 24 categorias de `config.json`, com tipo e valor padrão |
| | [Temas](temas) | Temas built-in, pré-visualização, criação customizada e via plugin |
| | [FAQ](faq) | Perguntas frequentes e solução de problemas |
| | [Solução de Problemas](troubleshooting) | Diagnóstico técnico avançado: comandos, logs, causas |

## Editando

| | Documento | Conteúdo |
| --- | --- | --- |
| | [Editor](editor) | Syntax highlighting, autocomplete, snippets, minimap, dobramento |
| | [Inteligência do Editor](inteligencia-editor) | Multi-Cursor, Smart Tips, Complexity Lens, Code Rhythm, Edit Heatmap |
| | [KDocs](kdocs) | Documentação nativa (Python/Rust/Go/Ruby/Lua/C++/C#/JSDoc), hover balloon |
| | [Linting & LSP](linting) | ESLint, Flake8, Mypy, Pylint, language servers externos |
| | [Debug](debug) | Depuração real via DAP/debugpy: breakpoints, stepping, variáveis, console |
| | [Git](git) | Painel Git completo, autenticação HTTPS/SSH, blame inline |
| | [Terminal](terminal) | Shell integrado, múltiplas sessões, REPLs |
| | [Workspace & Produtividade](workspace-projeto) | Workspace Switcher, Templates, Code Runner, Macros, Key Remapper, Trust |
| | [Utilitários de Desenvolvimento](utilitarios-dev) | Formatador, Variáveis de Ambiente, Grafo de Dependências |

## Assistente e conectividade

| | Documento | Conteúdo |
| --- | --- | --- |
| | [Assistente de IA](ia) | Providers, Skills, 40 ferramentas, Approval Gate, Diff interativo |
| | [Chat ao Vivo](chat) | Cliente multi-protocolo: IRC, XMPP, Matrix, Slack, Discord, Telegram, Mattermost, MQTT e WebSocket |
| | [SSH Remoto](remote-ssh) | Edição de arquivos em servidores remotos via SSH/SFTP |
| | [Colaboração em Tempo Real](colaboracao) | Edição simultânea do mesmo arquivo via WebSocket, cursores remotos |

## Ferramentas e extras

| | Documento | Conteúdo |
| --- | --- | --- |
| | [Recursos Avançados](recursos-avancados) | SQL Studio, Task Manager, LSP, Diff visual, Bookmarks |
| | [Recursos Exclusivos](recursos-exclusivos) | Vim Mode imersivo, Zen Mode, Zen Media, easter eggs |
| ✦ | [K-UI](kui) | Engine holográfica: nebulosas, animações cósmicas, easter eggs |
| | [Sistema & Performance](sistema-performance) | Pip Manager, Process Manager, Modo Performance, Cursor, Remote Browser |
| | [Backups, Lixeira & Arquivos](backups-lixeira-arquivos) | File Timeline, Lixeira, Visualizador de ZIP/RAR/7z |
| | [Painel de Saída](output) | Output Panel: canais, níveis de log e bridge de logging |
| | [Acessibilidade](acessibilidade) | Alto contraste, modos para daltonismo, navegação por teclado |
| | [Editor de Imagens (Paint)](paint) | Editor de imagens básico, embutido ou standalone |
| | [Utilitários Pessoais](utilitarios-pessoais) | Calendário, Calculadora, Relógio/Alarmes/Cronômetro |
| | [Incorporar Programas e Preview Web](embed-e-preview) | `/codis app` (adotar/iniciar janelas) e navegador real embutido |
| | [DOOM Embutido](doom) | `/codis doom`: motor, IWAD e reparentamento da janela |

## Para quem desenvolve

| | Documento | Conteúdo |
| --- | --- | --- |
| | [Plugins](plugins) | API: eventos, painéis, storage, sandbox, hot-reload |
| | [Script de inicialização](script-de-inicializacao) | `~/.codis/startup.py`: o que pode ser alterado, quando roda, erros e cuidados |
| | [Extensões de outros editores](extensoes-compat) | Temas, snippets e linguagens de extensões do VS Code, Sublime, JetBrains, Emacs, Eclipse, Pulsar, Notepad++, Geany, Kate e outros |
| | [Arquitetura](arquitetura) | Estrutura de módulos, fluxo de inicialização, dependências |
| | [Builds & CI/CD](builds) | Empacotamento (PyInstaller/ZIP) e os 3 workflows do GitHub Actions (CI commit → build → release) |
| | [Atualizador](updater) | Modos SMART/ZIP/REINSTALL/FORCE/BINARY, backup e rollback, caminhos protegidos |
| | [Testes](testes) | Suíte de testes, fixtures, convenções e como contribuir com testes |

***

## Visão Geral

O **Codis** é um editor de código desktop completo construído sobre Python 3 e Tkinter. Apesar de usar uma stack de UI clássica, o projeto leva o Tkinter além dos seus limites:

*   **K-UI** - engine de renderização cósmica com nebulosas, auroras e partículas animadas em thread separada (PIL)
*   **Vim Mode** - janela CLI imersiva separada com 6 modos do Vim
*   **Zen Media** - player de áudio e vídeo integrado ao Modo Zen, com backend VLC/MPV não-bloqueante
*   **KDocs** - motor de documentação universal com suporte nativo a Python (Google/NumPy/Sphinx), Rust, Go, Ruby, Lua, C/C++, C# e mais
*   **LSP** - integração nativa com servidores de linguagem externos (pylsp, tsserver, rust-analyzer…)
*   **IA multi-provedor** - Anthropic, OpenAI, OpenAI-compatível, Gemini, Ollama e modelos GGUF locais, com 15 Skills e 40 ferramentas
*   **SQL Studio** - banco de dados integrado com suporte a SQLite, PostgreSQL, MySQL e DuckDB
*   **Task Manager** - quadro Kanban com agendador de comandos shell integrado
*   **Plugins** - API completa com sandbox estática, eventos com prioridade e armazenamento persistente por plugin

***

## Licença

MIT - © KillovSky
