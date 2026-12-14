# Projetos de Power BI — Portfólio

**Projeto acadêmico do bootcamp de Analista de Dados da Generation Brasil.**

Coleta de dashboards em Power BI, cada um com print do painel e diagrama do modelo de dados. O arquivo `.pbix` não está incluído; a apresentação é feita pelas imagens.

---

## StreamPlay — Streaming de Filmes

Projeto de análise de dados sobre uma base **fictícia** de streaming de filmes, desenvolvido no bootcamp de Analista de Dados da Generation Brasil.

O painel investiga quanto tempo os assinantes assistem por sessão e como esse consumo varia por **plano, dispositivo, gênero e período**.

## Dashboard

![Dashboard em Power BI](assets/streamplay-dashboard.jpg)

## Página de insights

![Página de insights e conferência de métricas do StreamPlay](assets/streamplay-insights.jpg)

## Modelo de dados

![Diagrama do modelo de dados](assets/streamplay-modelo.png)

Modelo estrela: `dim_filme` e `dim_usuario` (1) se relacionam com `fato_visualizacao` (N) pelas chaves `filme_id` e `usuario_id`.

## Observações

- 55.000 sessões · tempo médio de 90,93 min · mediana de 88 min.
- O arquivo `.pbix` não está neste repositório; este README apresenta o projeto por meio das imagens do painel.

---

## Livraria Horizonte — Catálogo de Livros

Dashboard em Power BI de um catálogo de livros, com indicadores de **preço médio**, **total de livros** e distribuição por **gênero/categoria**, com filtro por gênero.

## Dashboard

![Dashboard em Power BI](assets/livraria-dashboard.jpg)

## Modelo de dados

![Diagrama do modelo de dados](assets/livraria-modelo.png)

## Observações

- Preço médio: R$ 23,64 · Total de livros: 20 (valores exibidos no painel, sujeitos aos filtros).
- O arquivo `.pbix` não está neste repositório; este README apresenta o projeto por meio da imagem do dashboard.

---

## Rota Viva — Turismo

Dashboard em Power BI sobre turismo, com **visitas por mês e região**, **receita** e **satisfação média**. O Sul lidera em visitas, receita e satisfação; a região Central tem a menor satisfação.

## Dashboard

![Dashboard em Power BI](assets/turismo-dashboard.jpg)

## Modelo de dados

![Diagrama do modelo de dados](assets/turismo-modelo.png)

## Observações

- Total de visitas: 42 Mil · Receita total: R$ 1,682 Mi · Média de satisfação: 4,2 (valores exibidos no painel).
- O arquivo `.pbix` não está neste repositório; este README apresenta o projeto por meio da imagem do dashboard.

---

## EcoAqua — Monitoramento Ambiental

Dashboard em Power BI de monitoramento ambiental, com indicadores como **pH médio**, **oxigênio médio**, **nitrogênio médio** e **eventos de poluição**, segmentados por data, uso da terra, região e evento de poluição.

## Dashboard

![Dashboard em Power BI](assets/ecoaqua-dashboard.jpg)

## Modelo de dados

![Diagrama do modelo de dados](assets/ecoaqua-modelo.png)

## Observações

- 50 estações monitoradas · Eventos de poluição: 54% (valores exibidos no painel).
- O arquivo `.pbix` não está neste repositório; este README apresenta o projeto por meio da imagem do dashboard.

---

## Compre+ — Vendas e Clientes

Projeto em Power BI com dois painéis: **Vendas** (receita, ticket médio, margem e devolução por categoria, região, canal e ano) e **Clientes** (clientes cadastrados/ativos, perfil, top clientes, estado e gênero).

## Dashboard

![Painel de Vendas Compre+](assets/compremais-dashboard.jpg)

![Painel de Clientes Compre+](assets/compremais-dashboard-2.jpg)

## Modelo de dados

![Diagrama do modelo de dados](assets/compremais-modelo.png)

## Observações

- Receita: R$ 7,69 Mi · Clientes cadastrados: 500 · Clientes ativos: 472 (valores exibidos nos painéis).
- O arquivo `.pbix` não está neste repositório; este README apresenta o projeto por meio das imagens dos dashboards.
