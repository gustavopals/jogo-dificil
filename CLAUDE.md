# CLAUDE.md

Jogo de navegador 2D de plataforma, difícil e preciso, com armadilhas inesperadas. A referência de sensação é Trap
Adventure 2 (mortes rápidas, humor cruel, aprender por tentativa e erro), mas a obra tem identidade própria: não copie
personagens, nomes, mapas, músicas, sprites, sons, UI nem layout de fases. Os assets precisam ser originais, gerados
para o projeto ou de licença compatível.

`CLAUDE.md` define como trabalhar; `IDEIA.md` define o que estamos criando. Registre lá toda ideia ou decisão de
design (personagens, mapas, armadilhas, música, progressão). O estado das fases e o próximo foco estão em
`ROADMAP.md`, que é a fonte.

## Comandos

- `npm run dev`: Vite em desenvolvimento. O Playwright sobe esse servidor sozinho na porta 5173.
- `npm run build`: `tsc --noEmit` e depois `vite build`.
- `npm run test`: Vitest (lógica pura).
- `npm run test:e2e`: smoke do Playwright no navegador. No WSL pode faltar lib do Chromium (`libnspr4`).
- `npm run lint`: ESLint com zero warnings.
- `npm run assets:*`: scripts que geram sprites, sheets e áudio (`pino-sheets`, `boss-sheets`, `environment`,
  `block-music`, `audio`). Os assets finais ficam versionados, então rode o script só ao mudar a origem.

Antes de concluir, rode lint, testes e build. Em mudança visual ou de jogo, valide no navegador com o smoke do
Playwright: tela, input, canvas e console sem erro.

## Princípios de gameplay

O jogo é difícil, mas não aleatório: a morte pode surpreender na primeira vez e precisa parecer compreensível depois.
Cada fase ensina uma ideia que a seguinte distorce. Por isso valem:

- Restart rápido, controles responsivos e checkpoints que evitem caminhada inútil.
- A falha é visível: o jogador entende por que morreu. Evite hitbox injusta, armadilha sem leitura possível,
  timing impossível em tela comum, física inconsistente e softlock.
- O jogo precisa funcionar mutado, com volume controlável, e não tocar áudio antes da interação que o navegador exige.

## Código

- TypeScript estrito, sem `any` (se for inevitável, um comentário curto diz por quê).
- Lógica pura fica separada da integração com o Phaser, para ser testável no Vitest.
- Fases, armadilhas e animações são dados declarativos; as animações ficam registradas em dados, não nas cenas.
- Constantes de gameplay têm nome; nada de número mágico.

## Armadilhas que o código não mostra

- Baseline visual HD: resolução 960x540, tile 32x32. Pino e bosses usam spritesheets de células 256x256 (sheets
  1024x1024), com filtro LINEAR só nessas texturas. O padrão está em `docs/hd-visual-standard.md`.
- Ambiente, armadilhas e itens são pixel art nativa 32x32 (projéteis pequenos, 16x16).
- Os PNGs por frame de Pino e bosses são fallback legado. `src/game/asset-load-policy.ts` proíbe preload do PNG
  legado junto com a sheet HD do mesmo personagem, porque duplica memória e textura.
- Os `src/data/levels/level-*.ts` usam coordenadas legadas (480x270, tile 16), e o registry aplica a migração 2x para o
  runtime HD. Fase nova pode usar a escala legada ou a HD, mas mantenha a consistência com `validateLevels`.
- Nomes de asset em kebab-case, por domínio (`player-idle.png`, `trap-spike-pop.wav`), sem `new.png` ou `sprite2.png`.
