## Porsche Sales Intelligence Dashboard

Dashboard interativo em HTML para análise de vendas Porsche, construído como um único arquivo estático (porsche_dashboard.html), sem servidor, sem build, sem dependências externas. Basta abrir no navegador.

O painel consome uma base de vendas (modelo, ano, cidade, forma de pagamento, preço, status de entrega) e responde a três perguntas de negócio:

- Quais os principais modelos vendidos por cidade:ranking de modelos com seletor de cidade em foco.
- Qual o ano-modelo que mais vendeu no período:gráfico por Model Year com destaque automático para o ano líder.
- Insights de vendas por cidade:cards com faturamento, ticket médio, forma de pagamento preferida e leitura textual gerada dinamicamente para as principais cidades.

Além disso, um painel de instrumentos no topo, inspirado no cluster de um Porsche, mostra faturamento, volume de vendas, ticket médio e % de entregas. Tudo recalculado em tempo real com filtros combináveis que afetam todas as seções simultaneamente.

## Stack técnica
HTML + CSS + JavaScript puro, sem frameworks.  
Gráficos renderizados em SVG nativo, escritos à mão, sem bibliotecas externas, o que garante que o dashboard funcione 100% offline e sem dependência de CDN.  
Dados embutidos diretamente no arquivo (RAW_DATA), já tratados: registros com data de venda inválida são identificados e tratados separadamente nas visões de tendência temporal.  

Você pode acessar por:  
https://gabrielalunardi.github.io/Dashboard-porsche-sales/



 ** Observações sobre os dados **  
-Este é um conjunto de dados sanitizado para fins de demonstração.  
-Os valores exibidos não refletem preços oficiais Porsche.  
-Registros sem data de venda válida são contabilizados nos KPIs gerais, mas excluídos do gráfico de tendência mensal, que depende de datas.  
