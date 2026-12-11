# Análise de Atrasos e Cancelamentos de Voos

## Sobre o projeto

Este projeto de análise de dados investiga atrasos, cancelamentos e desempenho operacional de companhias aéreas e aeroportos dos Estados Unidos, utilizando dados referentes ao período de janeiro de 2025 a agosto de 2026.

O objetivo é identificar padrões operacionais, avaliar indicadores de pontualidade e cancelamento e investigar fatores temporais associados aos atrasos dos voos.

O projeto utiliza Python, Pandas, SQL, Excel e Power BI para explorar, preparar, analisar e visualizar os dados.

## Perguntas de negócio

A análise busca responder às seguintes perguntas:

1. Quais companhias aéreas apresentam o melhor desempenho operacional, considerando pontualidade, cancelamentos e volume de voos?
2a. Quais aeroportos apresentam maior movimentação total, considerando partidas e chegadas?
2b. Quais aeroportos de origem apresentam as maiores taxas de voos com atraso na partida de 15 minutos ou mais?
3. Quais dias da semana e meses apresentam as maiores taxas de atraso nos voos?

## Objetivos da análise

- Avaliar o desempenho das companhias aéreas considerando pontualidade, cancelamentos e volume de voos.
- Identificar aeroportos com maior movimentação e maiores índices de atrasos.
- Investigar quais dias da semana e meses apresentam maiores taxas de atrasos.
- Desenvolver indicadores e visualizações que facilitem a interpretação dos resultados.
- Documentar os critérios metodológicos, resultados e conclusões das análises.

## Ferramentas e tecnologias

- **Python:** linguagem utilizada para exploração, tratamento e análise dos dados.
- **Pandas:** biblioteca para manipulação, organização e análise de dados.
- **SQL (DuckDB):** ferramenta prevista para executar consultas SQL, realizar filtros, agrupamentos e relacionamentos entre os dados nas próximas etapas do projeto.
- **Excel:** apoio na organização, conferência e análise das informações.
- **Power BI:** desenvolvimento de dashboards e visualizações interativas.
- **Git e GitHub:** versionamento e documentação do projeto.

## Base de dados

O projeto utiliza o dataset **US Flight Delays & Cancellations (2025–2026)**, disponibilizado na plataforma Kaggle pelo usuário `samuelpombourcq`.

- **Fonte original informada:** U.S. Bureau of Transportation Statistics (BTS).
- **Plataforma:** Kaggle.
- **Período:** janeiro de 2025 a agosto de 2026.
- **Licença informada na página do dataset:** CC0 (domínio público).

**Fonte:** https://www.kaggle.com/datasets/samuelpombourcq/us-flight-delays-and-cancellations-2025-2026

### Arquivos utilizados

O conjunto de dados disponibiliza cinco arquivos. Neste projeto, são utilizados três:

| Arquivo | Registros | Descrição |
|---|---:|---|
| `flights_sample.csv` | 500.000 | Informações individuais dos voos |
| `airlines.csv` | 14 | Indicadores e informações das companhias aéreas |
| `airports.csv` | 361 | Informações e características dos aeroportos |

Os arquivos `daily_airport_stats.csv` e `flights.parquet` não fazem parte do escopo atual do projeto.

### Estrutura dos dados

Os principais relacionamentos identificados são:

- `flights_sample.csv` e `airlines.csv`: relacionamento pela coluna `airline_code`.
- `flights_sample.csv` e `airports.csv`: relacionamento pelas colunas `origin` e `dest` com `iata_code`, conforme o aeroporto de origem ou destino.

## Perfil inicial dos dados

A etapa inicial de exploração identificou as seguintes características:

- **Registros:** 500.000 voos.
- **Colunas:** 40.
- **Período:** 01/01/2025 a 31/08/2026.
- **Meses representados:** 20.
- **Voos cancelados:** 8.884.
- **Duplicidades:** nenhum registro duplicado foi identificado na verificação inicial.

### Indicadores de atraso

Foram investigadas e validadas as seguintes variáveis:

- `arr_del15`: indicador de atraso na chegada igual ou superior a 15 minutos.
- `dep_del15`: indicador de atraso na partida igual ou superior a 15 minutos.

Na validação inicial, ambos apresentaram correspondência de 100% com seus respectivos campos de atraso, considerando os registros com valores disponíveis.

Também foi identificado que os 8.884 voos cancelados apresentam valores ausentes em `arr_delay`, comportamento esperado para voos que não chegaram ao destino programado.

### Causas dos atrasos

O conjunto de dados apresenta cinco colunas relacionadas às causas dos atrasos:

- `carrier_delay`: atrasos atribuídos à companhia aérea.
- `weather_delay`: atrasos relacionados às condições meteorológicas.
- `nas_delay`: atrasos relacionados ao sistema de tráfego aéreo.
- `security_delay`: atrasos relacionados à segurança.
- `late_aircraft_delay`: atrasos relacionados à chegada tardia da aeronave.

Os valores ausentes dessas variáveis também foram investigados durante o perfil inicial dos dados.

## Como reproduzir a análise

Para reproduzir o projeto:

1. Clone este repositório do GitHub.
2. Baixe o dataset original pela página do Kaggle.
3. Extraia os arquivos utilizados.
4. Crie a pasta `dados/` na raiz do projeto.
5. Coloque os seguintes arquivos nessa pasta:
   - `flights_sample.csv`
   - `airlines.csv`
   - `airports.csv`
6. Configure o ambiente Python e instale as dependências necessárias para executar os notebooks.
7. Utilize o DuckDB para executar as consultas SQL, conforme a implementação das análises.

**Importante:** os arquivos CSV não são armazenados no GitHub, pois estão incluídos no `.gitignore`. Portanto, cada pessoa deverá baixar os dados diretamente do Kaggle para reproduzir as análises.

## Estrutura do projeto

A estrutura será organizada para separar os dados, notebooks, consultas SQL e documentação:

```text
atrasos_voos_data_analysis/
│
├── dados/
│   ├── flights_sample.csv
│   ├── airlines.csv
│   └── airports.csv
│
├── notebooks/
│   └── 01_perfil_dados.ipynb
│
├── registro/
│   ├── apostas.md
│   ├── perfil_dados.md
│   └── definicoes.md
│
├── sql/
│
├── README.md
└── .gitignore
```

*Estrutura de referência: novos arquivos serão adicionados conforme o desenvolvimento do projeto.*

## Etapas do projeto

1. Organização e compreensão da base de dados.
2. Inspeção e perfil inicial dos dados.
3. Definição dos critérios metodológicos.
4. Preparação e tratamento dos dados.
5. Desenvolvimento das consultas SQL com DuckDB.
6. Análise das três perguntas de negócio.
7. Validação e interpretação dos resultados.
8. Preparação dos dados e desenvolvimento dos dashboards no Power BI.
9. Documentação das conclusões e comparação com as hipóteses iniciais.

## Próximos passos

Após concluir as análises descritivas e responder às perguntas de negócio, poderão ser exploradas possibilidades de aplicação de técnicas de Machine Learning para investigar a previsão de atrasos de voos.

Essa possibilidade será considerada como uma evolução futura, fora do escopo principal da análise atual.

## Status do projeto

**Em desenvolvimento.**

A inspeção inicial e o perfil dos dados foram realizados utilizando Python e Pandas. Os relacionamentos entre as tabelas, os indicadores de atraso, os cancelamentos e os primeiros indicadores por companhia aérea também foram investigados.

As próximas etapas envolvem consolidar as definições metodológicas, desenvolver as consultas SQL, aprofundar as análises de negócio e construir os dashboards no Power BI.
