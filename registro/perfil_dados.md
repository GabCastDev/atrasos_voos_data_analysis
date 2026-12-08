
# Perfil dos dados

Data: 08/12/2026

## 1. Estrutura do arquivo
- **Pergunta:** Quantas linhas e colunas existem?
- **Aposta:** 
- **Resultado:** 500.000 linhas e 40 colunas.
- **Significado:** O arquivo contém 500 mil registros de voos para análise.

## 2. Período dos dados
- **Pergunta:** Qual é a primeira e a última data?
- **Aposta:**
- **Resultado:** 01/01/2025 a 31/08/2026.
- **Significado:** Os dados abrangem 20 meses, sem meses ausentes.

## 3. Valores ausentes
- **Pergunta:** Quais colunas possuem valores vazios?
- **Aposta:** Esperava encontrar mais valores ausentes nas informações de cancelamentos e causas de atrasos.
- **Resultado:** `cancellation_reason`, `cancellation_code`, `carrier_delay`, `carrier_delay`, `weather_delay`, `security_delay`, `late_aircraft_delay`, `nas_delay`, `dep_time`, `air_time`, `actual_elapsed_time`, `arr_del15`, `taxi_in`, `wheels_off`, `dep_delay`, `dep_del15`, `arr_delay`, `arr_time`, `taxi_out`, `wheels_on`
- **Significado:** A ausência de valores pode estar relacionada à natureza dos dados, como voos não cancelados ou situações em que determinada informação não se aplica. Antes de realizar cálculos, será necessário investigar o motivo desses vazios para evitar interpretações incorretas.

## 4. Cancelamentos e atrasos
- **Pergunta:** O que acontece com `arr_delay` quando `cancelled = 1`?
- **Aposta:**  Acredito que arr_delay ficará vazio (NaN), pois um voo cancelado não chega ao destino.
- **Resultado:** Os 8.884 voos cancelados possuem arr_delay vazio (NaN).
- **Significado:** A ausência de `arr_delay` nos voos cancelados é esperada, pois não houve chegada ao destino programado. Portanto, esses registros não devem ser considerados no cálculo da pontualidade de chegada.

## 5. Causas dos atrasos
- **Pergunta:** Quais colunas identificam as causas dos atrasos?
- **Aposta:**
- **Resultado:** `carrier_delay`, `weather_delay`, `nas_delay`, `security_delay` e `late_aircraft_delay`.
- **Significado:**

## 6. Relacionamento entre tabelas
- **Pergunta:** Quais colunas permitem relacionar as tabelas?
- **Aposta:**
- **Resultado:** `airline_code` relaciona voos e companhias; `origin` e `dest` relacionam voos e aeroportos por `iata_code`.
- **Significado:** A tabela de voos permite combinar informações das companhias e dos aeroportos.

## 7. Comparação das taxas
- **Pergunta:** As taxas calculadas na amostra são próximas das taxas de `airlines.csv`?
- **Aposta:** Acredito que haverá pequenas diferenças entre as taxas, pois estamos trabalhando com uma amostra de 500 mil voos.
- **Resultado:** As taxas calculadas na amostra apresentaram valores próximos aos indicadores de airlines.csv, tanto para pontualidade quanto para cancelamentos. Foram observadas pequenas diferenças entre as companhias.
- **Significado:** A proximidade dos valores indica que os cálculos realizados na amostra são coerentes com os indicadores disponibilizados em airlines.csv. Entretanto, as diferenças mostram que os resultados não são exatamente iguais, possivelmente devido às diferenças de período, volume de dados e critérios de cálculo.
