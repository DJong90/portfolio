# Diário da sineira

Landing page editorial que conta, em forma de diário, a viagem de uma sineira por um vale onde o sol parou de nascer. Usa fotos 3D em tela cheia e animações ligadas à rolagem.

**[Ver a página](https://djong90.github.io/portfolio/diario-da-sineira/)**

![Casa de palafita com janelas acesas refletidas na água escura](foto_vila.jpg)

## Efeitos

- Abertura animada e títulos que se revelam palavra por palavra
- Texto de introdução que acende conforme a rolagem
- Cena da floresta fixa na tela, com aproximação da câmera
- Cards empilhados que recuam quando o próximo chega
- No celular, cada deslize encaixa o próximo card por cima do anterior
- Paralaxe nas fotos de tela cheia
- A última cena amanhece quando chega à tela

Com "reduzir movimento" ativado, ou se as bibliotecas não carregarem, a página aparece sem animações e com todo o conteúdo.

## Tecnologias

- HTML, CSS e JavaScript
- [GSAP](https://gsap.com/) 3.13.0 com ScrollTrigger
- [Lenis](https://github.com/darkroomengineering/lenis) 1.3.4
- Cenários modelados por script e renderizados no Blender (Cycles)

As bibliotecas e as fontes vêm de CDN, então a página precisa de internet para mostrar as animações.

## Como adaptar

1. Troque os arquivos `foto_*.jpg` por imagens de 1600 × 900 e as `pe_*.jpg` (celular) por imagens de 800 × 1600, com os mesmos nomes.
2. Edite os textos no `index.html`.
3. Mude as cores em `:root`, no início do arquivo.

## Rodar no computador

Na pasta do projeto:

```bash
python3 -m http.server 8000
```

Depois, abra `http://localhost:8000`.

## Créditos

História e fotografias em 3D originais, criadas por Franciscus De Jong ([Dejongtech](https://www.instagram.com/dejong.tech/)) com apoio de IA.
