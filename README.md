# Bandeiras circulares dos países — SVG

Contém **249 ficheiros SVG**, um por cada entrada de país/território ISO 3166-1 disponibilizada pela base `pycountry` instalada durante a geração.

## Estrutura
- `svg/xx.svg` — SVG circular individual, nomeado pelo código ISO alpha-2 em minúsculas.
- `countries.json` — índice com código, nome, emoji e caminho do SVG.
- `index.html` — galeria de pré-visualização.

## Utilização
```html
<img src="svg/ao.svg" width="40" height="40" alt="Angola">
```

## Nota importante sobre o desenho
Para manter os ficheiros leves e sem dependências externas, o símbolo da bandeira é um emoji de bandeira Unicode dentro de uma máscara circular SVG. A aparência depende do suporte a emojis coloridos do sistema/fonte do dispositivo; não são desenhos vetoriais independentes dos detalhes de cada bandeira. Para renderização idêntica em todos os dispositivos, substitua os emojis por paths vetoriais oficiais.
