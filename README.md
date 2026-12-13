# Cubo CSS

Um cubo 3D feito com transformações e `@keyframes` do CSS, girado por botões.

![HTML5](https://img.shields.io/badge/HTML5-e34f26?logo=html5&logoColor=white)
![CSS 3D](https://img.shields.io/badge/CSS-transforma%C3%A7%C3%B5es%203D-1572b6)
![JavaScript](https://img.shields.io/badge/JavaScript-f7df1e?logo=javascript&logoColor=black)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-blue)](LICENSE)

![Cubo colorido semitransparente no meio da rotação, abaixo dos três botões](docs/images/cubo.png)

[Ver outros projetos no hub](https://skti-dev.github.io/portfolio-vue-3/)

## Sobre

Projeto de estudo de CSS 3D: o desenho e a animação são todos do CSS, e o JavaScript só adiciona e remove classes. Não precisa de instalação, conta nem chave.

| Facilidade de uso | Status |
|---|---|
| Código pra estudo | Estudo |

## Funcionalidades

- Cubo de quatro faces laterais semitransparentes (vermelha, verde, azul e laranja), montado com `transform-style: preserve-3d`, `translate` e `rotateY`.
- Três animações de 3 segundos:
  - **RodarX 360º**: gira no eixo X.
  - **RodarY 360º**: gira no eixo Y.
  - **Rodar**: gira nos dois eixos ao mesmo tempo.

## Imagens

| Começo do giro | Perto do fim |
|---|---|
| ![Cubo com a face laranja à mostra, levemente inclinado](docs/images/frente.png) | ![Cubo visto de quina, com as faces coloridas sobrepostas](docs/images/verso.png) |

## Como usar

### Rodar localmente

Requisitos: um navegador moderno.

```bash
git clone https://github.com/skti-dev/CSS-Cube.git
cd CSS-Cube
```

Abra o arquivo `cubo.html` no navegador (duplo clique) e clique nos botões.

## Configuração

Não há variáveis de ambiente.

## Stack

- HTML
- CSS (transformações 3D e `@keyframes`)
- JavaScript puro

## Estrutura

```
cubo.html       # a página inteira: marcação, estilos e script
docs/images/    # capturas usadas neste README
```

## Licença

Código sob a licença MIT. Veja [`LICENSE`](LICENSE).

---

Feito por [Augusto Seabra](https://github.com/skti-dev) · parte do [hub de projetos](https://skti-dev.github.io/portfolio-vue-3/)
