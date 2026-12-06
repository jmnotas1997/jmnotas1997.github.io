# Ensaios Alienista

Site de poemas, ensaios, artigos e críticas de [@oalienistaa](https://www.instagram.com/oalienistaa/).

## Como está organizado

- `index.html`: o site (visual, menus, busca, leitura).
- `textos.json`: todos os textos. Cada um tem `id`, `tipo` (`poema`, `ensaio`, `artigo` ou `critica`), `data` (`AAAA-MM-DD`), `titulo` e `texto`.
- `admin/`: o painel para publicar, editar, apagar e datar textos, e ver as visitas.

## Publicar um texto

1. Abra o endereço do site com `/admin/` no final.
2. Na primeira vez, cole a chave de acesso do GitHub (o painel explica como criar).
3. Clique em **+ novo texto**, preencha e clique em **publicar**. O site atualiza em 1 a 2 minutos.

O GitHub aceita cerca de 10 publicações por hora. Para mudar várias datas, use **preencher datas** (vale como uma publicação só).

## Visitas

O site usa o [GoatCounter](https://ensaiosalienista.goatcounter.com). Cada texto é contado como uma página própria (`/textos/<id>`). Para os números aparecerem no painel, a opção **Allow using the visitor counter** precisa estar ligada nas configurações do GoatCounter.
