# Changelog — PaletteForge

Todas as mudanças relevantes deste projeto são registradas aqui, em pt-BR.
O formato segue a ideia do [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/).
Sem número nem data inventados: nem o README nem o `index.html` declaram um
número de versão ou a data de lançamento da versão atual.

## [Não publicado]

### Acessibilidade

- Foco visível ao navegar pelo teclado: contorno de 3 px na cor de destaque
  do projeto (`:focus-visible` em botões, links e campos), para deixar claro
  qual controle está focado.

## [Versão atual — sem número declarado]

Versão atual publicada. Recursos conforme descrito no `README.md`:

- Extrator de paletas para pixel art em arquivo único (`index.html`),
  HTML + CSS + JS puro, zero dependências e pt-BR, abrindo com o sprite da
  Lia como exemplo.
- Extrair a paleta de qualquer imagem por clique, arrastar para a página ou
  colar com `Ctrl+V`, sem enviar nada para servidor.
- Quantização por corte mediano no navegador, com controle de 4 a 32 cores;
  em imagens com poucas cores distintas, as cores saem exatas, sem mistura.
- Ordenar por frequência, matiz ou luminosidade e opção de ignorar o fundo
  branco (ideal para folhas de sprites).
- Clique numa cor copia o hex, com RGB, HSL, tons claros e escuros e
  contraste com branco/preto.
- Presets de Elarien prontos: Lia, Pôr do Sol, Floresta e Templo.
- Exportar em JSON, variáveis CSS, arquivo `.pal` (JASC) e tira PNG com a
  paleta.
