# Instruções para agentes de código

O jogo é o `index.html`, em um arquivo só, com CSS e JavaScript embutidos. Textos e comentários em português do Brasil.

## Regras

- Sem build e sem minificar. Dependências externas: Three.js r160 pelo jsDelivr, com `integrity`, e Google Fonts.
- Celular primeiro (Safari no iPhone), em pé e deitado. Alvos de toque de pelo menos 48px, `env(safe-area-inset-*)`, sem rolagem da página.
- Urgência de estratégia, não de reflexo: nada de cronômetro em segundos. Custos contam passos ou consertos, e o jogo avisa antes.
- Todo código do jogo é deduzido de um conceito, e a pista ensina o conceito.
- Ciência correta. Simplifique a linguagem, não a física.
- Nada de história solta: tudo se liga à arca, a Umbra, ao clarão (a Maré) ou aos quatro tripulantes. Lívia é a operadora do rádio de casa e irmã de Noa.
- Não quebre o progresso salvo (`entropia-zero-v1` e `entropia-zero-v1-caps`). Se mudar o formato, converta o antigo em `load()`.

## Onde fica cada coisa

- `ROOMS`, `DOORS`, `DECOR`: mapa, colisão e portas (`cod` liga a porta a um código)
- `O`: objetos, com custo de energia (`e`), entropia (`s`) e efeitos (`use`, `done`)
- `LOGS`, `CARDS`, `MEM`, `EC`, `TK`: registros, explicações, lembranças, ecos e conversas ao contrário. Em `TK`, a primeira pergunta é a certa; a tela embaralha
- `S`: estado salvo. `S.step` vai de 0 a 9, e `S.fl` guarda o que já foi feito
- `goal()`: objetivo atual e alvo da seta. `capN()`: capítulo
- `risk()`, `after()`: avisos e consequências dos consertos. `badAir()`, `stepAir()`: ar por sala
- `CODE`, `openPipes`, `openCirc`, `openValve`, `openLock`, `openSpec`, `openCesar`, `openVig`, `openEco`, `openHolo`: quebra-cabeças
- `inv`, `rec`, `stepInv()`: inverter a si mesmo. `conta`, `pull()`, `dump()`: final em que se traz um por um
- `ENDS`, `finale()`: os quatro finais
- `buildObject3D()`, `EX`, `buildHuman3D()`, `buildSpace3D()`, `R3D`, `draw()`: o 3D. 40 px do mapa = 1 metro (`U`)
- `fp`, `setFp()`, `fpB()`, `fpO`, `hand`: primeira pessoa. O giro (`cam.yaw`) é o mesmo nas duas visões. Em `draw()`, `F` indica primeira pessoa
- `Som`, `sfx()`, `somTick()`: som

## Antes de concluir uma mudança

Jogue do começo ao fim em 390x664 e 750x342, nas duas câmeras e sem erros no console, e abra os quatro finais: reator, Esclusa, Câmara e, com todos os registros, a foto e a planta, a cápsula do Dormitório. O botão Capítulos, no título, encurta o teste.
