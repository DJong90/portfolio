# Travessia de Orvane

Landing page de scrollytelling em que a rolagem conduz um filme em 3D. O visitante é a câmera: atravessa uma vila no lago, uma floresta de bétulas e um mar congelado até chegar a um sino de bronze.

**[Ver a página](https://djong90.github.io/portfolio/travessia-de-orvane/)**

![Vila de palafitas com janelas acesas em um lago ao anoitecer](cena0.jpg)

## Como funciona

- **Filme:** quadros em WebP desenhados em um `<canvas>`: 96 na versão deitada e 72 na versão em pé, feita para o celular. A posição da rolagem escolhe o quadro, com uma transição suave entre eles.
- **No celular:** cada passada de dedo leva à cena seguinte, e o filme avança sozinho até ela.
- **Sino:** o vale fica de noite até o visitante tocar o sino. O balanço clareia da noite para o dia, com uma badalada gerada no navegador pela Web Audio API.
- **Acessibilidade:** com "reduzir movimento" ativado, ou sem JavaScript, o filme dá lugar a fotos estáticas com o mesmo texto.

## Tecnologias

HTML, CSS e JavaScript puro, sem bibliotecas. Cenários modelados por script e renderizados no Blender (Cycles). Fontes do Google Fonts.

## Arquivos

| Caminho | Conteúdo |
| --- | --- |
| `index.html` | Página completa: textos, estilos e código |
| `filme/` | Quadros da travessia, para telas largas |
| `pe/` | Quadros da travessia em pé, para celular |
| `sino/` | Balanço do sino: `n` noite, `d` dia (`pn` e `pd` em pé) |
| `cena0.jpg` a `cena5.jpg` | Fotos da versão estática |

## Rodar no computador

Na pasta do projeto:

```bash
python3 -m http.server 8000
```

Depois, abra `http://localhost:8000`.

## Créditos

História e cenários originais, criados por Franciscus De Jong ([Dejongtech](https://www.instagram.com/dejong.tech/)) com apoio de IA.
