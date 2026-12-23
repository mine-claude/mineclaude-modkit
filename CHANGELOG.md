# Mudanças do modkit

## 0.5.0 — 2026-12-23

- Ecologia e criação de mobs, detalhe de superfície e rastros, trilha com climas, itens e mobs no chão, conjuntos de blocos desenhados e demais APIs das máquinas

## 0.4.0 — 2026-12-22

- Entram: zonas de som (server.addSoundZone em caixa, esfera ou área), portais sem emenda (ctx.portals), vistas remotas (ctx.views), teleporte que mantém o movimento, kit de máquinas com tempo (Processor), telas declaradas com widgets, slots fantasma e abas, cabeçalho/rodapé padrão na GUI, receitas por tag de material, bestiário do jogador e gameNow no cliente.

## 0.3.1 — 2026-12-20

- Entram os móveis: ctx.blocks.furniture registra peças de várias células (até 4 por eixo), cortadas por célula, com giro, assentos para sentar, guardar itens no bloco-âncora, portas que abrem em uso e luz que acende com um clique (FurnitureInfo no bloco). Protocolo 122.

## 0.3.0 — 2026-12-20

- Saem as salas, partidas e áreas solo (Room*, Solo*, MatchWonEvent, ClientReceiveVoteEvent): o jogo agora é o jogo base mais o SDK. Entram: luzes dinâmicas genéricas (heldLight em item; light em mob, projétil e partícula; dynamicLight em bloco e por estado; ctx.render.lights com add, attach e flash), chama viva nos modelos (quad com fire: flame | glow | spark), plantas de estrutura tipadas e com lógica (BlueprintsApi, PlanContext, StructureDefinition, StampOptions), lugares com entrada e saída (PlacesApi), habilidades e talentos (AbilitiesApi, TalentBranchDef), cardumes que nadam (Swim*), gravidade e corpos celestes (GravitySample, BodyFrame).

## 0.2.7 — 2026-12-01

- Liquidos por quantidade (world.liquidAt/addLiquid/takeLiquid, fluido com puddle e viscosity), interface por ancoras (ctx.ui.gui.anchored e place), mapa (ctx.client.surfaceAt, surfaceArea, worldKey; topBlock com liquid e floor; player com color), menus em pixel com onDrag e onRelease

## 0.2.6 — 2026-11-30

- Inventário com cursor (protocolo 109): actions.down/over/up/outside, grade 300..309, onDrag/onRelease em ctx.screens.client

## 0.2.5 — 2026-11-24

- ctx.client.media: devices()/onDevicesChange(), gain e monitor com setGain/setMonitor ao vivo, as tres limpezas do navegador como opcao, openedDeviceId() e capabilities().pipeline (processor | worklet, por causa do Firefox). action.keys() passa a responder a tecla que o jogador escolheu. O volume de UM stream de audio vai a 400%.

## 0.2.4 — 2026-11-24

- Itens novos do jogo nos tipos (gases e escada: BaseItemName)

## 0.2.3 — 2026-11-24

- o aviso dos arquivos gerados passa a citar o comando novo do jogo (bun run sdk:sync): o kit virou submodulo do jogo e a geracao tem um comando so

## 0.2.2 — 2026-11-24

**`bunx mineclaude-modkit pack` falhava dizendo que precisava do Bun.** O executável começa com
`#!/usr/bin/env node`, e o `bunx` respeita isso: rodava o kit no Node, onde o `Bun.build` não existe. Ou seja, o
comando recusava por falta do Bun justamente quando era o Bun que o havia chamado. Só funcionava com
`bun --bun x mineclaude-modkit pack`.

Agora, quando o comando precisa do Bun (`build` e `pack`) e o processo não é o Bun, o executável **se re-executa com
`bun`**, repassando os argumentos, a saída e o código de saída. Sem o Bun no PATH, a mensagem diz o que instalar.
`new`, `check`, `sdk` e `help` continuam rodando no Node, sem salto nenhum.

A CI passou a rodar a CLI pelos quatro caminhos — `bunx`, `npx`, `node` e `bun` — a partir do pacote instalado de
verdade, e não só do checkout.

Também: o script `prepare` saiu do `package.json`. O `dist/` é versionado, então não há nada para compilar na
instalação, e um `prepare` que chama o `tsc` quebraria quem instala o pacote sem as dependências de desenvolvimento.

## 0.2.1 — 2026-11-24

Correções do empacotamento da própria Release, achadas pela suíte de contrato do jogo:

- O cabeçalho da casca (`runtime/mineclaude-sdk.js`) e o comentário do empacotador de um arquivo
  (`templates/pack.mjs`) citavam caminhos internos do repositório do jogo. Os dois arquivos vão para dentro de cada
  mod, então agora saem reescritos: o comando que os gera é nomeado como `modkit`, sem caminho de motor.
- O workflow de Release falhava ao renomear o pacote para um nome que o `bun pm pack` já tinha dado.

## 0.2.0 — 2026-11-24

A API do jogo andou bastante desde a 0.1.0. Esta versão traz o contrato em dia: a casca, os tipos, as regras e a
documentação saíram todos da mesma fonte, de uma vez.

**Novo na API (tipado e documentado, com exemplo em `docs/ctx.md`):**

- **`ctx.modifiers` — os modificadores de mundo.** Os interruptores com nome da tela "Criar mundo", as predefinições
  e o que cada um embrulha: `register`, `preset`, `gate`, `get`, `enabled`, `has`, `list`, `presets`, `categories`,
  a árvore por `parent`, `legacy` e as regras de jogo embrulhadas. A mudança de um modificador chega pelo evento de
  servidor `worldModifierChanged` (`name`, `value`, `old`) — este grupo não tem `onChange`.
- **`ctx.gases` cresceu.** O `register` aceita `spectrum` e `visibility.nakedEye` (o gás que se vê a olho nu);
  `source`, `field`, `device` (com `power`, `filter` e `pending`), a semântica de pendência de `sample`, `room` e
  `volumeAt`, mais `view` e `outdoor`.
- **Telas de controle.** O esquema `controls` de uma tela: `switch`, `button`, `selector`, `slider`, `slot`,
  `readout` e `graph`, com `readControls`, `onControl` e `controlsHint` — o painel de uma máquina.
- **O clique agachado.** `e.sneaking` em `onInteract` / `onUse`: a ação rápida, em vez de abrir o painel.
- **A propriedade de bloco `trunk`.** Troncos naturais de árvore: um cubo sólido para o jogo, desenhado como tronco
  detalhado pelo navegador.
- **O mundo sem teto de altura.** Não há mais altura fixa de construção; acima da faixa gerada o mundo vai em seções
  verticais de 16³.
- **`ctx.render.graphics().planetCurve`.** A curvatura do planeta, que faltava nas declarações de tipo.
- **As regras de jogo** que o mod base registra, por `ctx.rules`.

**Protocolo de rede:** versão **107** (modificadores de mundo no `welcome`).

**O que NÃO faz parte do kit:** o apelido e o login do jogador. Um mod não cria contas nem lê senhas.

**O kit em si:**

- **Escrito em TypeScript estrito.** As fontes são `src/*.ts` com `strict: true`, e o pacote leva o compilado
  (`dist/`: JavaScript mais os `.d.ts`), então roda no Bun e no Node sem passo de build na máquina de quem usa.
  O `tsc --noEmit` é verde na CI, e a CI só publica a Release se a prova de ponta a ponta passar.
- **Consumível como pacote.** `package.json` com `name` `@mineclaude/modkit`, mapa de `exports` por módulo
  (`/pack`, `/check`, `/rules`, `/versions`, `/sdk`, `/mod-types`) e o executável `mineclaude-modkit`.
  A Release traz o `.tgz` (`bun pm pack`) e o `.zip` do kit inteiro; dá para instalar direto do repositório com
  `bun add github:mine-claude/mineclaude-modkit#v0.2.0`. **Não** é publicado no npm.
- **`modkit new` cria o mod em TypeScript** por padrão (`--js` para JavaScript). Os mods de exemplo também são TS.
- **A CLI é a mesma coisa como biblioteca:** `import { checkMod } from '@mineclaude/modkit/check'`.
- Documentação em português: o guia longo, a referência do `ctx` grupo por grupo, começar, empacotar e versionar.

**Empacotamento:**

- `animations/` entrou na lista de pastas de recurso. Um mob com `animations: "animations/<nome>.animation.json"`
  tinha o arquivo deixado de fora do pacote em silêncio, e só falhava no servidor.
- Os lados em `scripts` saem no pacote na ordem em que o autor os escreveu, igual ao empacotador do jogo: o
  `package.json` é serializado, então outra ordem seria outro arquivo.
- O empacotador deste kit, o `tools/pack.mjs` que viaja dentro de cada mod e o empacotador do próprio jogo são
  comparados byte a byte por uma suíte no repositório do jogo, nos mods publicados e num mod recém-criado.
- **Corrigido:** o build passou a rodar com a pasta do mod como raiz. O Bun escreve o caminho de cada módulo num
  comentário do pacote, relativo à raiz, então montar de outro lugar mudava os bytes do `.mcmod` (a Release deixava
  de ser reproduzível) e ainda escrevia o caminho da máquina do autor dentro do arquivo publicado.

## 0.1.0

Primeira separação do contrato público: a casca `mineclaude-sdk.js`, as declarações de tipo, a CLI (`new`, `build`,
`pack`, `check`), o modelo de mod e o workflow de Release por tag.
