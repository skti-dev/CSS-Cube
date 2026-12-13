# CSS-Animations

Cubo 3D feito em HTML, CSS e JS: as faces são montadas e animadas com transformações 3D e `@keyframes` do CSS, e um pouco de JavaScript dispara as rotações pelos botões.

## Funcionalidades

- Cubo com quatro faces laterais semitransparentes (vermelha, verde, azul e laranja) posicionadas com `transform-style: preserve-3d`, `translateZ` e `rotateY`.
- Três botões de animação, cada uma com duração de 3 segundos:
  - **RodarX 360º**: gira o cubo 360° no eixo X.
  - **RodarY 360º**: gira o cubo 360° no eixo Y.
  - **Rodar**: gira nos eixos X e Y ao mesmo tempo.

## Stack

- HTML
- CSS (transformações 3D e `@keyframes`)
- JavaScript puro (apenas adiciona e remove as classes de animação)

Tudo está em um único arquivo, `cubo.html`, sem dependências nem etapa de build.

## Como abrir

1. Clone ou baixe o repositório.
2. Abra o arquivo `cubo.html` em qualquer navegador moderno (duplo clique ou arraste o arquivo para uma janela do navegador).
3. Clique nos botões para ver as rotações.

## Licença

Distribuído sob a licença MIT. Veja [`LICENSE`](LICENSE).
