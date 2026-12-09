# 🎨 PaletteForge — Extrator de paletas para pixel art

![HTML](https://img.shields.io/badge/HTML-5-orange) ![CSS](https://img.shields.io/badge/CSS-3-blue) ![JS](https://img.shields.io/badge/JS-puro-yellow) ![zero dependências](https://img.shields.io/badge/dependências-zero-brightgreen) ![pt-BR](https://img.shields.io/badge/idioma-pt--BR-green)

Suba qualquer imagem e extraia a paleta de cores dela — perfeita para pegar as cores exatas das suas folhas de sprites e reusar em qualquer desenho.

![Demonstração](assets/demo.gif)

## ✨ O que ele faz

- **Extrair paleta de qualquer imagem** — clique, arraste para a página ou cole com `Ctrl+V`
- **Quantização por corte mediano** direto no navegador, com controle de **4 a 32 cores**
- **Cores exatas em pixel art** — se a imagem tem poucas cores distintas, elas saem exatas, sem mistura
- **Ordenar** por frequência, matiz ou luminosidade
- **Ignorar fundo branco** — ideal para folhas de sprites (dá para desligar)
- **Clique numa cor e copie o hex** — com RGB, HSL, tons claros e escuros, e contraste com branco/preto
- **Presets de Elarien** — Lia, Pôr do Sol, Floresta e Templo, prontos para usar
- **Exportar** — JSON, variáveis CSS, arquivo `.pal` (JASC, abre no Aseprite e cia) e tira PNG com a paleta
- **Lia de mascote** — abre com o sprite dela como exemplo

## 🚀 Como usar

1. Abra o site (ou o `index.html` direto no navegador — não precisa de servidor)
2. Arraste uma imagem, clique para escolher ou cole com `Ctrl+V`
3. Ajuste o número de cores e a ordenação
4. Clique numa cor para copiar o hex — ou exporte a paleta inteira

![Editor](assets/print-editor.png)
![Preset Pôr do Sol](assets/print-preset.png)

## 🛠️ Como funciona

- **Arquivo único** (`index.html`), HTML + CSS + JS puro, **zero dependências**
- A extração amostra no máximo ~50.000 pixels (imagens grandes são reduzidas para 240px no lado maior, só para a análise)
- Se o número de cores distintas cabe no pedido, o app devolve as cores exatas; senão, usa corte mediano e tira a média de cada grupo
- Nada é enviado para servidor nenhum — tudo acontece no seu navegador

## ⚠️ Limites honestos

- Em fotos com milhares de cores, o corte mediano devolve médias aproximadas, não as cores originais exatas
- Imagens muito grandes são reduzidas para análise (a imagem original não é alterada)
- Copiar para a área de transferência depende da permissão do navegador
- Os presets são conjuntos fixos — para paletas novas, suba uma imagem

## 💜 Feito com

PaletteForge é parte da família Forge — feito para o fluxo de pixel art do Lia Adventure, junto com o [PixelForge](https://allyxzs.github.io/pixelforge/) (editor de pixel art), o [PianoMagic](https://allyxzs.github.io/pianomagic/) e o [BeatForge](https://allyxzs.github.io/beatforge/).

Feito com ♥ — suas imagens nunca saem do seu navegador.
