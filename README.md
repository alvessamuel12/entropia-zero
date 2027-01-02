# Entropia Zero

Jogo de ficção científica visto de cima, em português, feito primeiro para celular. Você acorda sem memória numa nave silenciosa e conserta o que quebrou invertendo a entropia dos objetos. Cada inversão importante apaga uma lembrança sua. São dez missões e quatro finais.

Há duas versões, com a mesma história e o mesmo progresso salvo, e nenhuma etapa de build:

- `index.html`: 2D, sem bibliotecas. Roda em qualquer celular.
- `3d.html`: 3D com [Three.js](https://threejs.org) r160 (licença MIT), carregado pelo jsDelivr. Precisa de internet para abrir.

O som mistura gravações reais (`sons.js`, todas CC0, com origem em `CREDITOS-SOM.md`) e síntese no navegador. As fontes vêm do Google Fonts.

**Jogue:** [Versão 2D](https://alvessamuel12.github.io/entropia-zero/) · [Versão 3D](https://alvessamuel12.github.io/entropia-zero/3d.html)

## Como jogar

| Ação | Celular | Computador |
|---|---|---|
| Andar | Joystick à esquerda | WASD, setas ou clique |
| Interagir | Botão claro | E |
| Inverter entropia | Segurar o botão verde | Segurar Q |
| Girar a câmera (3D) | Arrastar fora do joystick | Arrastar com o mouse, ou Z e X |
| Aproximar (3D) | Pinça com dois dedos | Roda do mouse |

- Cada inversão gasta energia e aumenta a entropia da nave. Em 100, outro sistema quebra.
- O radiador, na Engenharia, baixa a entropia. O dínamo recarrega a energia.
- Examine antes de inverter: a ordem dos consertos importa.

O progresso fica salvo no navegador.

## Rodar

Abra `index.html` no navegador. Para publicar pelo GitHub Pages: **Settings → Pages → Deploy from a branch → main → / (root)**.

## Ciência e ficção

Entropia, conservação de energia, pressão, radiação e órbitas seguem a física real, em linguagem simples. O inversor, a sonda e as pessoas que andam para trás no tempo são ficção.
