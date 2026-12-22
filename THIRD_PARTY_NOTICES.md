# Avisos de terceiros

Partes da interface (casca, primitivos visuais, conversa, linhas de ferramenta, painel da sessão, catálogo e
configurações de subagentes, avisos de término) e do backend (subagentes em segundo plano, quadro de equipe, goal,
LSP, workflow, guardas do loop e ferramentas complementares) foram portadas do projeto
`deepseek-ai/deepseek-harness`. Cada arquivo portado indica no topo o caminho de origem. As cores da interface
foram remapeadas para a paleta do OffensiveHarness. Os portes do engine do Caveman estão descritos abaixo e em `NOTICE`.

## deepseek-ai/deepseek-harness — Licença MIT

```
MIT License

Copyright (c) 2026 DeepSeek

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## JuliusBrussee/caveman (engine de compressão) — Licença Apache-2.0

Copyright 2026 Julius Brussee. Os módulos de `crates/oh-core/src/economy/` marcados no topo com
`Portado de JuliusBrussee/caveman engine/<arquivo>.go (Apache-2.0, commit …)` são portes para Rust
de `engine/` no commit `c5fea1e` (`git describe` `v5.1.0-4-gc5fea1e0`; o store CCR ainda segue o commit `2e068f7`): `engine.go` (fluxo de `Compress`), `detect.go`, `result.go`, `filewrap.go`,
`listing.go`, `codexexec.go`, `retrieve_query.go`, `tokens/tokens.go`, `safety/safety.go`,
`contextwindow/contextwindow.go` (BM25) e `compressors/relevance.go`, `compressors/code_listing.go`, além dos
compressores por tipo relacionados em `NOTICE` ("Outros portes"). Cada arquivo lista as alterações e as divergências
(`// DIVERGÊNCIA:`). A licença Apache-2.0 completa está em `licenses/Apache-2.0-caveman.txt` (cópia verbatim do
LICENSE do upstream) e em https://www.apache.org/licenses/LICENSE-2.0. Os textos de `crates/oh-core/src/economy/skills/*.md`
são traduções dos `SKILL.md` do Caveman (commit `c5fea1e`). Os goldens em `crates/oh-core/src/economy/tests/golden/` e
`crates/oh-core/tests/golden/caveman/` são saídas do programa Go original sobre entradas próprias e sobre fixtures e
testdata do upstream.

## tiktoken-rs — Licença MIT

Crate `tiktoken-rs` 0.12.1 (vocabulário `o200k_base` embutido) usada em `economy/tokens.rs` no lugar de
`tiktoken-go/tokenizer`. Dependências novas no `Cargo.lock`: `tiktoken-rs`, `fancy-regex`, `bit-set`, `bit-vec`.


## Fontes embutidas

- **Geist** e **Geist Mono** — SIL Open Font License 1.1, Copyright (c) 2023 Vercel, in collaboration with
  basement.studio. O app embute instâncias estáticas (pesos 400, 500,
  600 e 700, em TTF) geradas das fontes variáveis com o fonttools, sem mudar o desenho dos
  glifos; elas ficam em `crates/oh-app/assets/fonts/`, junto do texto da licença (`OFL.txt`). A licença não declara
  Reserved Font Name, então as instâncias mantêm os nomes Geist e Geist Mono.
- **Symbols Nerd Font Mono** — MIT, Copyright (c) 2014 Ryan L McIntyre. Texto em
  `crates/oh-app/assets/fonts/SymbolsNerdFont-LICENSE.txt`.

## REA e dsh-reverse-engine

O motor de engenharia reversa `rea-agents` (morluto/rea, MIT) é usado como processo externo opcional
(`crates/oh-core/src/rea/`); nenhum código dele é copiado. O arquivo de dados `crates/oh-core/src/rea/rea_families.json` é
derivado de `lib/rea-catalog.json` do pacote npm `dsh-reverse-engine` 0.1.8 (Apache-2.0, Copyright 2026 Zmang-Tech),
gerado de `rea-agents` 7.0.0 (MIT, Copyright 2026 morluto); a atribuição também consta no campo `_source` do JSON.

## T3 Code (pingdotgg/t3code) — MIT

Checkpoints por turno, commit/push/PR por aprovação, terminal integrado e modos de acesso se inspiram em ideias de
produto do T3 Code (MIT, Copyright (c) 2026 T3 Tools Inc.). Trechos **portados** no app original e, dele, para a interface GPUI
(caminhos do frontend antigo, no histórico do git; cada arquivo cita a origem no topo):
`src/lib/useResizeDrag.ts` (`apps/web/src/hooks/useResizeDrag.ts`), o pré-carregamento por intenção em
`src/features/chat/lib/sessionPrefetch.ts` (`useThreadIntentPrefetch.ts`), o fade de blocos em streaming em
`src/styles/motion.css` (`apps/web/src/index.css`), o teto do "Parando…" em `src/lib/useStopRequest.ts`
(`ComposerPrimaryActions.tsx`) e o cache LRU de linhas do tempo em `src/components/ui/useLoad.ts`
(`ChatView.logic.ts`). A comunicação com o Codex `app-server` (`crates/oh-core/src/cli_agent/app_server.rs`) foi portada
para Rust de `packages/effect-codex-app-server/src/{protocol,client}.ts` e `apps/server/src/provider/codexLaunchArgs.ts`
(sequência de handshake, argumentos de lançamento, tratamento de pedidos do servidor); a classificação de erros e o
uso do Claude Code de `ClaudeAdapterV2`; as regras de delegação de `orchestrationInstructions.ts`
(`chat/subagent/agents/system_prompt.rs`); o estado vivo das sessões do `ThreadShell` (`sessions/organize.rs`); e o
aviso de chamada aprovada antes da queda de `RestartContinuation.ts` (`chat/subagent/agents/activation.rs`).

## Orca (stablyai/orca) — MIT

Padrões de interface do Orca (MIT, Copyright (c) 2026 Lovecast Inc.):
Parar do usuário mostrado como interrupção neutra, não falha (`StatusIndicator.tsx`), aviso de carregamento com
atraso (`NativeChatLoadingCue.tsx`) e redimensionamento escrito no DOM com gravação única ao soltar
(`PaneSplitResizeHandle.tsx`). As origens estão citadas nos comentários dos arquivos que as usam.

A comunicação com o Claude Code e o Codex (`crates/oh-core/src/cli_agent/`) foi portada para Rust de
`src/main/claude/claude-stream-json-connection.ts`, `src/main/claude/sdk-transport/claude-agent-sdk-control-requests.ts`
e `src/main/codex/app-server/*`; o encerramento da árvore de processos da CLI de `killCodexAppServerProcessTree`, a
varredura dos grupos de processo do TTY ao fechar um PTY (`crates/oh-core/src/platform.rs`) de
`posix-pty-process-groups.ts` e a devolução de avisos não entregues à fila de `mailbox-delivery-finalization.ts`.

## Claude Agent SDK (@anthropic-ai/claude-agent-sdk) — só o protocolo

O formato das mensagens `stream-json` e de controle do Claude Code foi lido no SDK (v0.3.341) e reimplementado em
Rust (`crates/oh-core/src/cli_agent/claude.rs`); **nenhum código do SDK foi copiado** nem é distribuído.

## HackerNoon Pixel Icon Library — MIT

Copyright (c) 2023 HackerNoon (`@hackernoon/pixel-icon-library` 1.1.0, https://github.com/hackernoon/pixel-icon-library).
A arte dos ícones pixel vem do pacote, sem mudar a geometria, convertida em arquivos SVG em
`crates/oh-app/assets/icons/oh/`. Os glifos de
traço desse catálogo e os desenhos de tipo de arquivo (`crates/oh-app/assets/icons/oh/file/`) vêm do
`deepseek-ai/deepseek-harness` (MIT, acima) ou são desenhos próprios do OH. Texto da licença MIT: o mesmo da seção do `deepseek-harness`, com o
aviso de copyright da HackerNoon.

## Dependências

Os crates Rust (`Cargo.toml`/`Cargo.lock`) são usados sob as licenças de cada projeto.

## Caveman (JuliusBrussee/caveman) — Apache-2.0

Portes do engine de compressão (ver `NOTICE` e `licenses/Apache-2.0-caveman.txt`).

## Lucide

O app GPUI inclui vetores de [lucide-static 0.468.0](https://github.com/lucide-icons/lucide/tree/0.468.0).
Os arquivos usam a cor do tema e alguns estados selecionados usam preenchimento.
A licença e os créditos estão em [licenses/Lucide-0.468.0.txt](licenses/Lucide-0.468.0.txt).
