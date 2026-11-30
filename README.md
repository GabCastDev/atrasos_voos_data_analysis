# Análise de Atrasos e Cancelamentos de Voos

## Sobre o projeto

Este projeto tem como objetivo analisar dados de voos dos Estados Unidos, abrangendo o período de janeiro de 2025 a agosto de 2026, para identificar padrões de atrasos e cancelamentos.

A análise busca compreender o desempenho das companhias aéreas, identificar aeroportos com maiores índices de atrasos e investigar como fatores temporais podem influenciar a pontualidade dos voos.

## Pergunta de negócio

Como identificar padrões de atrasos e cancelamentos de voos nos Estados Unidos e avaliar o desempenho das companhias aéreas e dos aeroportos com base nos dados históricos de 2025 e 2026?

## Objetivos da análise

- Avaliar o desempenho das companhias aéreas considerando pontualidade, cancelamentos e volume de voos.
- Identificar aeroportos com maior movimentação e maiores índices de atrasos.
- Investigar quais dias da semana e meses apresentam maiores taxas de atrasos.
- Desenvolver análises e visualizações que facilitem a interpretação dos resultados.

## Ferramentas utilizadas

- **SQL:** consultas, filtros, agrupamentos e relacionamentos entre tabelas.
- **Python:** linguagem utilizada para exploração e análise dos dados.
- **Pandas:** biblioteca para tratamento, organização e manipulação dos dados.
- **Excel:** apoio na organização e análise das informações.
- **Power BI:** criação de dashboards e visualizações interativas.

## Base de dados

O projeto utiliza o dataset **US Flight Delays & Cancellations (2025–2026)**, disponibilizado na plataforma Kaggle pelo usuário `samuelpombourcq`.

- **Fonte original:** U.S. Bureau of Transportation Statistics (BTS).
- **Plataforma:** Kaggle.
- **Período:** janeiro de 2025 a agosto de 2026.
- **Licença informada:** CC0 (domínio público), conforme a descrição do dataset.

**Link para download:**  
https://www.kaggle.com/datasets/samuelpombourcq/us-flight-delays-and-cancellations-2025-2026

### Arquivos utilizados

O dataset disponibiliza cinco arquivos. Neste projeto, serão utilizados três:

| Arquivo | Registros | Descrição |
|---|---:|---|
| `flights_sample.csv` | 500.000 | Informações individuais dos voos |
| `airlines.csv` | 14 | Informações das companhias aéreas |
| `airports.csv` | 361 | Informações dos aeroportos |

Os arquivos `daily_airport_stats.csv` e `flights.parquet` não serão utilizados nesta versão do projeto.

### Como reproduzir a análise

1. Acesse o link do Kaggle e baixe o dataset.
2. Extraia os arquivos baixados.
3. Crie a pasta `data/raw/` na raiz do projeto.
4. Coloque nela os três arquivos CSV utilizados.
5. Instale o DuckDB para executar as consultas SQL.
6. Execute os arquivos SQL disponíveis no repositório.

**Importante:** os arquivos CSV não são armazenados no GitHub, pois estão incluídos no `.gitignore`. Cada pessoa deverá baixá-los diretamente do Kaggle e colocá-los na pasta `data/raw/` para reproduzir a análise.

### Banco de dados

As consultas SQL serão realizadas utilizando o **DuckDB**, que permite consultar os arquivos CSV diretamente, sem necessidade de importação prévia para um banco de dados.

## Etapas do projeto

1. Organização e compreensão da base de dados.
2. Limpeza e tratamento dos dados.
3. Análise exploratória dos dados (EDA).
4. Investigação das perguntas de negócio.
5. Criação de dashboards no Power BI.
6. Apresentação dos resultados e conclusões.

## Próximos passos

Após concluir a análise exploratória, poderão ser desenvolvidos modelos de machine learning para investigar a possibilidade de prever atrasos e identificar fatores associados à ocorrência dessas situações.

## Status do projeto

🚧 Em desenvolvimento.

Os resultados, gráficos e dashboards serão adicionados conforme o avanço das etapas de análise.