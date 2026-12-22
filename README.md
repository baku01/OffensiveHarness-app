<div align="center">

<img src="docs/icon.png" alt="Ícone do Offensive Harness: uma estrela vermelha de quatro pontas" width="128" height="128">

# Offensive Harness

**O agente de IA para segurança ofensiva que trabalha no seu Mac e, por padrão, pede a sua aprovação antes de agir.**<br>
Recon, auditoria de código, análise de binários e correções, com ferramentas reais, dentro do escopo que você define.

[![Downloads](https://img.shields.io/github/downloads/baku01/OffensiveHarness-app/total?color=e5484d&label=downloads)](https://github.com/baku01/OffensiveHarness-app/releases)
[![Última versão](https://img.shields.io/github/v/release/baku01/OffensiveHarness-app?color=e5484d&label=vers%C3%A3o)](https://github.com/baku01/OffensiveHarness-app/releases/latest)
![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon-555)
![Rust](https://img.shields.io/badge/100%25-Rust-b7410e?logo=rust)
![GPUI](https://img.shields.io/badge/interface-GPUI-e5484d)

**[Baixar a última versão](https://github.com/baku01/OffensiveHarness-app/releases/latest)**

[Instalação](#instalação) · [Primeiros passos](#primeiros-passos) · [Recursos](#recursos) · [Ferramentas](#as-63-ferramentas) · [Modelos](#modelos-e-provedores) · [Segurança](#segurança-e-privacidade) · [Dúvidas](#dúvidas-comuns)

<br>

<img src="docs/screenshots/network.png" alt="Conversa em que o agente mapeia uma rede de laboratório, com o painel Rede mostrando hosts, portas e serviços" width="920">

<sub>O agente mapeia uma rede de laboratório autorizada; o painel <b>Rede</b> organiza hosts, portas, versões e próximos passos.</sub>

</div>

> [!IMPORTANT]
> Feito para **testes autorizados**: pentest com contrato, laboratório próprio, CTF, pesquisa e defesa. Use apenas em
> alvos que você tem permissão para testar.

## Em resumo

Você conversa com o agente como num chat. Ele lê código, roda comandos, escaneia o escopo e propõe correções, e cada
passo aparece na conversa com o resultado. O app não tem servidor próprio: dados e ferramentas ficam na sua máquina, e
os modelos são os que **você** configura.

| | |
|---|---|
| **63 ferramentas nativas** | Arquivos, terminal, navegador, nmap, SAST, segredos, binários, memória de processos, LSP. Todas desligadas até você ligar. |
| **Aprovação com diff real** | Você vê o comando ou a alteração exata antes de ela acontecer. |
| **O modelo que você quiser** | Mais de 30 provedores prontos, modelos locais e as CLIs Claude Code, Codex, NotHoly e OpenCode. |
| **Subagentes e workflows** | Vários agentes em paralelo, com quadro de tarefas compartilhado. |
| **Uma cópia do código por conversa** | *Worktree* do git próprio, com checkpoints para voltar atrás. |
| **Custos às claras** | Gasto por modelo e por dia, economia de cache e limites das assinaturas. |
| **App nativo** | Interface e núcleo em Rust, sem Electron e sem navegador embutido na interface. |

## Instalação

Requer um Mac com **Apple Silicon** (M1 ou mais novo).

1. Baixe `Offensive-Harness-GPUI_<versão>_aarch64.app.zip` na
   [**última versão**](https://github.com/baku01/OffensiveHarness-app/releases/latest) e abra o zip.
2. Arraste o app para **Aplicativos**.
3. O app não é notarizado pela Apple, então o macOS bloqueia a primeira abertura. Libere com:

   ```sh
   xattr -dr com.apple.quarantine "/Applications/Offensive Harness GPUI.app"
   ```

Para conferir o download, baixe também o arquivo `.sha256` e rode `shasum -a 256 -c <arquivo>.sha256` na mesma pasta.

**Você também vai precisar de:**

- **Um modelo de IA:** uma chave de API, um Ollama local ou uma CLI já logada.
- **`git`**, para os worktrees e os checkpoints.
- **Opcionais:** `nmap` para o scan de rede; Node.js para o motor de engenharia reversa (REA).

## Primeiros passos

<img src="docs/screenshots/home.png" alt="Tela inicial com o campo de mensagem, o seletor de modelo e sugestões de tarefas por categoria" width="920">

1. **Adicione um provedor** em **Configurações → Provedores**, cole a chave (ou aponte para a CLI) e clique em
   **Testar**. Os modelos são descobertos sozinhos.
2. **Escolha uma pasta** para a conversa.
3. **Ligue as ferramentas** que a tarefa pede, no botão **Ferramentas** do campo de mensagem.
4. **Peça.** Use uma sugestão da tela inicial ou escreva; `@` cita arquivos e `/` abre os comandos.
5. **Aprove.** Permita uma vez, permita na sessão ou rejeite.

Alguns pedidos para começar:

```text
Rode code_audit neste repositório e priorize o que é explorável de fora.
Procure segredos expostos no projeto e diga quais precisam ser trocados.
Mapeie 10.10.20.0/24 (laboratório autorizado) e aprofunde nos serviços web.
Analise este binário: cabeçalho, entropia, strings suspeitas e próximos passos.
```

## Recursos

### Você vê o que o agente está fazendo

<img src="docs/screenshots/tools.png" alt="Linha do tempo de um turno, com leituras, comandos, edições, perguntas e a lista de tarefas" width="920">

- **Linha do tempo** de cada turno: o que foi lido, executado e alterado, com a saída de cada ferramenta e cores de
  sintaxe.
- **Raciocínio do modelo** na conversa, no ponto em que aconteceu, quando o provedor o envia.
- **Linha de estado** que diz o que está em andamento: pensando, rodando um comando ou esperando você.
- **Lista de tarefas** mantida pelo próprio agente.
- **Fila e "Enviar agora":** escreva enquanto ele trabalha; a mensagem espera a vez ou corrige o rumo na hora.
- **Perguntas:** quando falta uma decisão, o agente pergunta e espera.
- **Anexos** de imagem e PDF.

### Você aprova antes

<img src="docs/screenshots/approval.png" alt="Cartão de aprovação de uma edição, com o diff e as opções Rejeitar, Permitir uma vez e Permitir edições nesta sessão" width="920">

| Modo de acesso | O que roda sem clique |
|---|---|
| **Supervisionado** | Só leituras. Escritas, comandos e rede pedem aprovação. |
| **Auto-edição** | Leituras e edições dentro da pasta da conversa. |
| **Autônomo** | Tudo, menos as proibições fixas (chaves SSH, `.env` e similares), com registro na auditoria. |

- **Modo plano:** o agente só lê e propõe; você aprova o plano antes de qualquer alteração.
- **Revisar com IA:** peça a outro modelo uma segunda opinião sobre o pedido antes de decidir.

### Subagentes, equipe e workflows

<img src="docs/screenshots/subagents.png" alt="Painel Subagentes listando agentes em execução, concluídos, com falha e aguardando aprovação" width="920">

- **Subagentes em segundo plano**, cada um com o próprio modelo e esforço, com contexto limpo ou uma cópia da conversa.
- **Painel de subagentes** com estado, última ação e tempo; abra um para ler, interromper ou mandar mensagem.
- **Equipe:** um quadro de tarefas compartilhado entre os agentes.
- **Workflow:** um script que orquestra vários agentes: em paralelo, com verificação e consolidação.
- **Goal:** defina um objetivo longo com `/goal` e o agente segue nele até concluir, pausar ou você parar.
- **Duelo:** compare de 2 a 6 modelos no mesmo pedido.

### Recon, código e engenharia reversa

- **Rede:** `nmap` com hosts, serviços e um mapa da sub-rede reunindo todos os scans da conversa.
- **SAST e segredos:** injeção de comando, SQL dinâmico, TLS inseguro, chaves AWS, tokens do GitHub, PEMs e JWTs.
- **Binários (Mach-O, ELF e PE):** funções, desmontagem, referências, grafo de chamadas, proteções, assinatura e comparação entre versões.
- **Aplicativos:** APK, AAB, IPA, JAR, ASAR e `.app`: manifesto, classes, bytecode, janelas e IPC do Electron, endpoints, source maps e o que a versão publicada expõe.
- **Formatos:** .NET, Java, WebAssembly, Go, Rust, Swift, firmware, UEFI, Python compilado, EVM, SQLite, pcap, EVTX e outros.
- **Evidências:** cada conclusão guarda o arquivo, a análise e o trecho que a comprova, e pode ser reconferida depois. Roteiros prontos em `/investigar`, `/comparar-versoes` e `/crash`.
- **Tudo em Rust e só leitura:** nada é executado. O motor externo **REA** continua como opção.
- **Memória de processos:** busque, refine e edite valores na memória, com visão hexadecimal.
- **Navegador do agente:** ele navega, clica e lê páginas; você acompanha as capturas e pode assumir o controle.
- **Controle do computador:** o agente pode ver a tela e usar outros apps, com a sua aprovação.

### Terminal, arquivos e git

<img src="docs/screenshots/changes.png" alt="Painel Mudanças com os arquivos alterados por autor, o diff lado a lado e os botões Commit, Push e PR" width="920">

- **Terminal embutido** com cores e fonte de símbolos incluída. Para colorir e sugerir comandos enquanto você digita,
  instale os plugins: `brew install zsh-autosuggestions zsh-syntax-highlighting`.
- **Explorador de arquivos:** arraste do Finder para copiar para o projeto.
- **Mudanças:** cada arquivo alterado, quem alterou (agente, subagente ou externo) e o diff.
- **Checkpoints por turno:** volte a pasta da conversa para antes de qualquer turno.
- **Commit, push e pull request** direto do painel.

### Uso e custos

| Custo por modelo e por dia | Limites das assinaturas e saldo |
|---|---|
| <img src="docs/screenshots/usage.png" alt="Página de Uso com o custo total, o custo diário e o detalhamento por modelo" width="450"> | <img src="docs/screenshots/limits.png" alt="Aba Limites com as janelas de sessão e semanal do Claude Code e do Codex e o saldo da NotHoly" width="450"> |

- Custo e tokens por dia, por CLI e por modelo, com o que o cache economizou. Modelo sem preço aparece como "sem
  preço", nunca como US$ 0.
- Quanto resta das janelas do Claude Code e do Codex, e quando elas reiniciam.

### Economia de contexto

- Saídas longas são comprimidas e o original continua recuperável pelo agente.
- O histórico é resumido quando a janela do modelo enche, ou quando você pede com `/compact`.
- Estilos de resposta mais enxutos com `/caveman` e `/style`.

## As 63 ferramentas

Cada uma tem a própria permissão: perguntar, leitura automática ou negar.

| Grupo | Ferramentas |
|---|---|
| **Arquivos** | ler, escrever, aplicar patch, remover, listar, buscar por nome e por conteúdo, hash, ler imagem |
| **Código** | mapa do repositório, LSP, SAST (`code_audit`), segredos (`secret_scan`) |
| **Execução** | `bash`, tarefas em segundo plano, terminais interativos |
| **Web e rede** | busca, leitura de páginas, navegador, `nmap` |
| **Engenharia reversa** | binários (`binary_analyze`), aplicativos (`app_analyze`), formatos (`format_analyze`), evidências (`evidence`), memória de processos, REA |
| **Agentes** | subagentes, mensagens, equipe, workflow |
| **Sessão** | lista de tarefas, goal, perguntas, busca em conversas, skills |
| **Sistema** | controle do computador, recursos MCP |

Servidores **MCP** e **LSP** entram pela mesma tela, em **Configurações → Ferramentas**.

## Modelos e provedores

| Provedores e modelos | Ferramentas e permissões |
|---|---|
| <img src="docs/screenshots/providers.png" alt="Configurações de Provedores com NotHoly, Claude, OpenAI e Ollama" width="450"> | <img src="docs/screenshots/tools-settings.png" alt="Configurações de Ferramentas com permissões por ferramenta" width="450"> |

- **APIs:** OpenAI, Anthropic, Google, DeepSeek, OpenRouter, NotHoly, Moonshot, Groq, Mistral, xAI, Z.AI, MiniMax,
  Together, Fireworks, Hugging Face, NVIDIA e outras, ou qualquer URL compatível.
- **Local:** Ollama, sem chave.
- **CLIs com o login que você já tem:** Claude Code, Codex, NotHoly CLI e OpenCode. O app avisa quando há atualização
  delas e atualiza pela barra lateral.
- **Esforço de raciocínio** com os níveis que cada modelo aceita.
- **Ultracode**, para dividir trabalhos grandes entre subagentes e conferir o resultado, em qualquer provedor.
- **Modo rápido**, nos modelos que o oferecem; custa mais.

## Comandos úteis

| Comando | O que faz |
|---|---|
| `/plan` | Liga o modo plano |
| `/goal <objetivo>` | Define um objetivo para uma tarefa longa |
| `/access` | Alterna o modo de acesso |
| `/audit`, `/secrets`, `/binary` | Prontos para SAST, segredos e binários |
| `/diff`, `/files`, `/terminal`, `/browser` | Abrem os painéis |
| `/worktree` | Isola a conversa num worktree do git |
| `/compact`, `/clear` | Resume o contexto ou recomeça sem ele |
| `/status`, `/help` | Estado da conversa e lista completa |

`⌘K` abre a paleta de comandos, `⌘,` as Configurações e `⌘B` a barra lateral.

## Segurança e privacidade

- **Local por padrão.** O app fala com os provedores que você configurou, com os alvos que você aprovou e com o GitHub,
  para procurar atualizações.
- **O que o agente lê vai para o modelo que você escolheu.** Isso inclui chaves que estejam nos arquivos ou nas saídas
  dos comandos: elas não são mascaradas. Para dados que não podem sair da máquina, use um modelo local.
- **Chaves de API** ficam num arquivo local com permissão só do seu usuário (sem criptografia), ou no Keychain com
  `OH_SECRETS_BACKEND=keyring`.
- **Auditoria:** o que o agente pediu e fez fica numa trilha encadeada com HMAC; alterar ou apagar uma linha fica
  visível em **Configurações → Atividade e auditoria**.

## Atualizações

O app procura versões novas 8 segundos depois de abrir e a cada 6 horas. Ele avisa, e só baixa e reinicia quando você
pede. O arquivo é conferido por SHA-256 antes da troca.

## Dúvidas comuns

**O macOS diz que o app está danificado ou não pode ser aberto.** É a quarentena de apps não notarizados. Rode o comando
`xattr` da [instalação](#instalação).

**Tem para Windows, Linux ou Mac Intel?** Por enquanto não; só Apple Silicon.

**Já uso a versão anterior do app. Perco as conversas?** Não. A versão nova abre o mesmo banco. Feche a antiga antes, as
duas não funcionam ao mesmo tempo.

**O código é aberto?** Não. Este repositório traz só os downloads e a documentação.

**Achei um problema.** Abra uma [issue](https://github.com/baku01/OffensiveHarness-app/issues/new) com a versão (em
**Configurações → Sobre**) e o que aconteceu. Não cole chaves nem dados de clientes.

## Licenças e créditos

O app incorpora software de terceiros; os avisos estão em [NOTICE](NOTICE),
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) e [licenses/](licenses).

<sub>As imagens usam dados de demonstração e foram feitas na versão anterior da interface; detalhes podem variar.</sub>
