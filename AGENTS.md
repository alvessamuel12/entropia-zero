# Instruções para agentes de código (Copilot e outros)

Jogo em um único arquivo: `index.html`, com CSS e JavaScript embutidos. Textos e comentários em português do Brasil.

## Regras

- Mantenha um arquivo só, sem bibliotecas, sem build e sem minificar. Fontes do Google são a única dependência externa.
- Celular primeiro (Safari no iPhone), em pé e deitado. Alvos de toque de pelo menos 48px, respeitando `env(safe-area-inset-*)`, sem rolagem da página.
- Canvas 2D com poucas partículas (limite em `part`). Evite filtros e sombras no laço de desenho.
- Os conceitos científicos devem estar corretos. Simplifique a linguagem, não a física.
- Não quebre o progresso salvo (`entropia-zero-v1` no localStorage). Se mudar o formato, converta o antigo.

## Onde fica cada coisa em `index.html`

- `ROOMS`, `DOORS`, `DECOR`: mapa e colisão
- `LOGS`, `CARDS`: história e explicações científicas
- `MEM`, `lose()`: lembranças que as inversões apagam (`S.lost`)
- `ENDS`, `finale()`: os três finais
- `GR`, `stepGhosts()`, `drawGhosts()`: tripulação invertida, pegadas e sons
- `CEIL`, `LAMPS`, `drawMap()`, `spr()`: luz, cenário e volume das peças
- `O`: objetos, com custo de energia (`e`), entropia (`s`), textos e efeito do conserto (`done`)
- `S`: estado salvo. `S.step` vai de 0 a 9 e define a missão
- `goal()`: objetivo atual e alvo da seta
- `m1`, `m2`, `rebreak`, `vent`, `fail`: regras das missões e da entropia
- `update(dt)` e `draw()`: laço do jogo
- `openLog`, `openSol`, `openOrb`: painéis do registro, do espectro e da órbita

## Antes de concluir uma mudança

Jogue do início ao fim em 390x664 e 750x342, sem erros no console. Teste também consertar o reator antes do incêndio: ele deve quebrar de novo. Abra os três finais: reator, Esclusa e, com todos os registros, a foto e a planta, a cápsula do Dormitório.
