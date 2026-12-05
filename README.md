# Dashboard Comercial: Performance de Vendas (Power BI)

Dashboard interativo em Power BI com indicadores de vendas, evolução por categoria, influenciadores-chave e análise por estado. Mini-Projeto 2 de estudo, feito para praticar modelagem, medidas e design de relatórios.

## Páginas

O relatório tem 3 páginas, com navegação por botões no topo e a mesma identidade visual em todas.

### 1. Vendas (visão geral)

![Página Vendas](img/01_vendas.png)

- **Indicadores:** total de vendas (R$ 359,31 mil), valor médio por venda (R$ 786,23), número de vendas (457) e média de comissão (2,14%).
- **Venda por categoria, fabricante e segmento.**

### 2. Evolução

![Página Evolução](img/02_evolucao.png)

- **Valor da venda por ano e categoria:** gráfico de linhas de 2012 a 2015, com uma linha por categoria.
- **Valor médio por segmento:** Corporativo R$ 2,2 mil, Industrial R$ 1,1 mil e Doméstico R$ 0,6 mil.
- **Principais influenciadores:** visual de IA do Power BI que mostra o que aumenta a probabilidade de o segmento ser "Doméstico".

### 3. Regiões

![Página Regiões](img/03_regioes.png)

- **Vendas por estado** e **mapa de vendas** por estado.
- **Indicadores:** 14 lojas ativas, 10 cidades atendidas, 6 estados atendidos e custo total de R$ 60,67 mil.

## Principais achados

- **Eletrodomésticos concentram as vendas:** R$ 193 mil de R$ 359 mil, cerca de 54% do total.
- **Duas marcas respondem por metade das vendas:** Brastemp (R$ 93 mil) e Samsung (R$ 83 mil) somam cerca de 49%.
- **O segmento Doméstico domina:** R$ 256,8 mil, ou 71,47% das vendas. Mas o valor médio de cada venda é o menor (R$ 0,6 mil), contra R$ 2,2 mil no Corporativo.
- **Concentração geográfica:** São Paulo (R$ 184 mil) e Rio de Janeiro (R$ 107 mil) somam cerca de 81% das vendas, e Bahia e Paraná somam cerca de R$ 5 mil.
- **Evolução por categoria:** Eletrodomésticos é a mais volátil (pico em 2013, queda em 2014 e o maior valor em 2015). Celulares cresce de forma contínua, de perto de zero em 2012 para cerca de R$ 61 mil em 2015.

## O que foi usado no Power BI

- Cartões de indicador e medidas próprias (**Ticket médio** e **Comissão média**).
- Gráficos de barras, colunas, rosca e linhas.
- **Principais influenciadores** (visual de IA).
- **Mapa** com vendas por estado.
- **Navegação entre páginas** com botões, e tema visual padronizado (cores, cartões e título iguais nas 3 páginas).

## Estrutura da base

Tabela única `Vendas`, com campos como categoria, fabricante, segmento, loja, vendedor, estado, valor da venda e data da venda.

## Como abrir

1. Baixe o arquivo `dashboard_comercial.pbix`.
2. Abra no **Power BI Desktop** (gratuito, para Windows).
3. Navegue pelas páginas pelos botões no topo.

## Limitações e próximos passos

- Os achados descrevem o que os dados mostram, mas não explicam o motivo (campanhas, equipe ou concorrência não estão na base).
- O gráfico de influenciadores mostra associações entre campos, e não relações de causa.
- Próximos passos: incluir lucro e margem e adicionar um filtro por período.

## Ferramentas

Power BI Desktop (modelagem, medidas, visuais e navegação).
