# 📊 Opuline — Dashboard de Vendas em Power BI

Projeto desenvolvido durante o curso **Power BI** da Alura, com o objetivo de construir um dashboard executivo completo para uma marca fictícia de cosméticos e perfumaria (**Opuline**), cobrindo desde a análise de faturamento e metas até o desempenho individual de produtos.

## 🖼️ Preview

### Página "Relatório"
![Página de relatório com KPIs, meta e mapa](imagens/relatorio.png)

### Página "Produtos"
![Página de análise de produtos com ranking e dispersão](imagens/produtos.png)

## 🎯 Objetivo

Construir um painel visual e interativo capaz de responder, para gestores da marca:
- Qual o faturamento total e sua evolução ao longo do tempo?
- A meta de faturamento e a meta de nível de serviço (S2D) estão sendo atingidas?
- Como as vendas se distribuem geograficamente na América do Sul?
- Quais categorias e produtos individuais mais faturam?
- Como o desempenho se compara entre produtos de diferentes categorias (maquiagem, perfumes, skincare, cabelos)?

## 🧩 Estrutura do relatório

O arquivo `.pbix` contém **10 páginas**, sendo as duas principais (expostas ao usuário final) o **Relatório** e **Produtos**; as demais são páginas de apoio/construção usadas durante o desenvolvimento dos visuais.

| Página | Visuais utilizados | Descrição |
|---|---|---|
| **relatorio** | card, kpi, gauge, lineChart, map, clusteredBarChart, slicers, pageNavigator | Página principal: faturamento total, itens vendidos, indicador S2D (KPI vs. meta), velocímetro de meta de faturamento, receita ao longo do tempo, mapa geográfico de vendas e ranking por categoria |
| **produtos** | clusteredBarChart, scatterChart, slicers, pageNavigator | Ranking dos produtos mais vendidos e gráfico de dispersão (quantidade x faturamento) segmentado por categoria |
| faturamento por origem | pivotTable, tableEx, barChart, pieChart, slicer | Página de apoio — análise de faturamento por origem (nacional/internacional) |
| faturamento por produto | clusteredBarChart | Página de apoio — ranking auxiliar de produtos |
| faturamento por cidade | barChart, map | Página de apoio — distribuição geográfica |
| meta / ship2door | kpi, clusteredColumnChart, gauge | Página de apoio — construção do indicador de meta e S2D |
| grafico de dispersao | scatterChart | Página de apoio — construção do scatter plot |
| series temporais | lineChart | Página de apoio — construção da série histórica de receita |
| parametro comparacao | clusteredBarChart, slicer | Página de apoio — parâmetro "o que analisar" usado no comparativo de categorias |
| dica de ferramenta | ImageGrid (visual customizado) | Tooltip customizado com imagens dos produtos |

## 🛠️ Conceitos técnicos aplicados

- **Modelagem de dados**: relacionamento entre tabelas fato (vendas) e dimensões (produto, categoria, subcategoria, loja/origem, calendário)
- **DAX**: medidas de agregação (faturamento, itens vendidos), cálculo de metas e variação percentual (ex.: indicador S2D com meta de 8 e variação de +20,72%), e medida paramétrica para alternar entre categorias no comparativo de vendas
- **Parâmetros de campo (field parameters)**: usados no seletor "comparação categorias", que permite trocar dinamicamente o que é analisado no gráfico de barras
- **Segmentações (slicers)**: filtros por subcategoria, período (intervalo de datas) e origem (nacional/internacional)
- **Visuais nativos**: cartões de KPI, medidor (gauge), gráfico de linha, gráfico de barras, mapa e gráfico de dispersão
- **Visuais customizados (import de terceiros)**: Bubble Chart, Bubble Chart with Categorical Data e Image Grid
- **Navegação entre páginas**: uso de *page navigator* e botões para alternar entre as visões "relatório" e "produtos", simulando uma experiência de app
- **Formatação condicional**: cor verde/vermelha no indicador de S2D conforme o atingimento da meta
- **Tema visual customizado**: paleta escura personalizada com identidade visual da marca Opuline (logo, cores e imagens de fundo)

## 📦 Como abrir este projeto

1. Baixe o arquivo [`dashboard/curso_4_pronto.pbix`](dashboard/curso_4_pronto.pbix)
2. Abra com o **Power BI Desktop** (gratuito, disponível para Windows)
3. Explore os filtros de subcategoria, período e origem nas páginas "relatorio" e "produtos"

## 🧪 Tecnologias

- Power BI Desktop
- DAX (Data Analysis Expressions)
- Power Query (modelagem/transformação dos dados)

## 🎓 Sobre

Projeto feito como prática do curso de **Power BI** na [Alura](https://www.alura.com.br/).

---
