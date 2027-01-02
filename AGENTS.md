# Instruções para agentes de código (Copilot e outros)

Duas versões do mesmo jogo: `index.html` (2D) e `3d.html` (3D), cada uma em um arquivo só, com CSS e JavaScript embutidos. História, regras, painéis e som são iguais nas duas: mudou em uma, mude na outra. Textos e comentários em português do Brasil.

## Regras

- Mantenha um arquivo por versão, sem build e sem minificar. O 2D não usa bibliotecas. O 3D usa só o Three.js r160 pelo jsDelivr, com `integrity`: se trocar a versão, recalcule o hash.
- Celular primeiro (Safari no iPhone), em pé e deitado. Alvos de toque de pelo menos 48px, respeitando `env(safe-area-inset-*)`, sem rolagem da página.
- Canvas 2D com poucas partículas (limite em `part`). Evite filtros e sombras no laço de desenho.
- Os conceitos científicos devem estar corretos. Simplifique a linguagem, não a física.
- Não quebre o progresso salvo (`entropia-zero-v1` no localStorage). Se mudar o formato, converta o antigo.

## Onde fica cada coisa em `index.html`

- `ROOMS`, `DOORS`, `DECOR`: mapa e colisão
- `LOGS`, `CARDS`: história e explicações científicas
- `inv`, `rec`, `stepInv()`, `hold3()`: inverter a si mesmo e cooperar com o próprio passado
- `conta`, `pull()`, `dump()`: o final em que se traz a tripulação um por um
- `TK`, `openTalk()`: conversas em que a resposta vem antes da pergunta. A primeira opção da lista é a certa; a tela embaralha
- `openHolo()`: triangulação da origem do clarão. `RL`: pensamentos por sala
- `MEM`, `lose()`: lembranças que as inversões apagam (`S.lost`)
- `ENDS`, `finale()`: os quatro finais
- `GR`, `stepGhosts()`, `drawGhosts()`: tripulação invertida, pegadas e sons
- `CEIL`, `LAMPS`, `drawMap()`, `spr()`: luz, cenário e volume das peças
- `O`: objetos, com custo de energia (`e`), entropia (`s`), textos e efeito do conserto (`done`)
- `S`: estado salvo. `S.step` vai de 0 a 9 e define a missão
- `goal()`: objetivo atual e alvo da seta
- `m1`, `m2`, `rebreak`, `vent`, `fail`: regras das missões e da entropia
- `update(dt)` e `draw()`: laço do jogo
- `openLog`, `openSol`, `openOrb`: painéis do registro, do espectro e da órbita

## Só no `3d.html`

- Escala: 40 px do mapa = 1 metro (`U`). x do mapa = X, y do mapa = Z
- `MAT`, `bevel()`, `cyl()`: materiais e formas compartilhadas
- `buildObject3D(o)`: modelo de cada objeto, com `update(u)` de 0 (quebrado) a 1 (inteiro)
- `buildHuman3D()`, `ghostify()`, `buildSpace3D()`, `buildHull3D()`: pessoas, tripulação invertida, espaço e casco
- `R3D`: salas, com paredes que baixam e teto que some. `cam`: giro, inclinação e zoom
- `draw()`: atualiza a cena e desenha nomes e setas na camada `#o2`

## Som, nas duas versões

- `sons.js`: gravações CC0 em base64, `SOM_DADOS`. Sem ele, o jogo usa síntese
- `Som`: motor de áudio. `sfx(nome)` toca um efeito; `somTick(dt)` cuida do ambiente

## Antes de concluir uma mudança

Jogue do início ao fim em 390x664 e 750x342, sem erros no console. Teste também consertar o reator antes do incêndio: ele deve quebrar de novo. Abra os quatro finais: reator, Esclusa e, com todos os registros, a foto e a planta, a cápsula do Dormitório.
