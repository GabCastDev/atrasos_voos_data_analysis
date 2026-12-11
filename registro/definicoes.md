# Definições metodológicas

Critérios usados nas análises deste projeto. Cada definição só entra aqui depois de aprovada.

**Nota de transparência:** antes de escrever estas definições, calculei no notebook (células 36 a 38) taxas de pontualidade e cancelamento por companhia. Os critérios abaixo foram definidos depois de ver esses números.

---

## D1. Definição de atraso

- **Decisão:** considerar um voo atrasado quando apresentar atraso igual ou superior a 15 minutos.

- **Justificativa:** O limite de 15 minutos está alinhado à convenção utilizada pelo Departamento de Transportes dos Estados Unidos (DOT), que considera um voo pontual quando chega ao portão com menos de 15 minutos de atraso em relação ao horário programado. Para verificar a consistência dos indicadores do dataset, foram comparados `arr_del15` com `arr_delay` >= 15 e dep_del15 com `dep_delay` >= 15. Nos dois testes, realizados sobre os registros com valores disponíveis, foi obtida concordância de 100% entre os indicadores e os atrasos calculados em minutos.

- **Alternativas consideradas:** Foram consideradas outras possibilidades de limite, como 5 e 30 minutos. A escolha de 15 minutos foi mantida por estar alinhada aos indicadores já disponíveis no dataset, permitindo utilizar as classificações existentes e comparar os resultados de forma consistente.

- **Limitações:** O limite de 15 minutos foi escolhido por ser o critério utilizado pelos indicadores de atraso disponibilizados no dataset. A comparação entre `arr_del15` e `arr_delay` >= 15, assim como entre `dep_del15` e `dep_delay` >= 15, apresentou 100% de correspondência nos registros com valores preenchidos, conforme verificação realizada com pandas.

- **Aprovada em:** 11/12/2026

---

## D2. Uso de `arr_del15`

- **Decisão:** Utilizar o `arr_del15` como identificador dos voos que chegaram com 15 minutos de atraso ou mais. Análises de pontualidade das companhias aéras e de atrasos por dia da semana e mês.

- **Justificativa:** A chegada representa o ponto final da viagem para o passageiro. Dessa forma, podemos avaliar se os voos chegaram conforme a previsão.

- **Alternativas consideradas:** O uso de `dep_del15`, que identifica o atrasos na partida. Essa alternativa foi descartada por conta que as análises tem como foco a pontualidade na chegada ao destino.

- **Limitações:** Um voo atrasado 15 minutos e um voo atrasado 57 horas contam igual: os dois valem 1 em `arr_del15`. Portanto, esse indicador identifica a ocorrência do atraso, mas não considera sua duração.

- **Aprovada em:** 09/12/2026

---

## D3. Uso de `dep_del15`

- **Decisão:** Utilizar o dep_del15 como identificador dos voos que partiram com 15 minutos de atraso ou mais. Será utilizado na análise dos aeroportos com maiores índices de atrasos.

- **Justificativa:** A partida representa a operação de saída dos voos nos aeroportos. Dessa forma, podemos avaliar quais aeroportos apresentam maiores proporções de partidas com atraso.

- **Alternativas consideradas:** O uso da `arr_del15`, que identifica o atrasos na chegada dos voos. Essa alternativa foi descartada por conta que a análise tem foco de avaliar a movimentação dos aeroportos e índice de atrasos. A análise tambem consiste em avaliar os aeroportos da origem do voo com o uso do `origin` 

- **Limitações:** O atraso de 15 minutos de uma partida de um voo e um voo com a partida atrasada de 58 horas contam igual: os dois valem 1 em `dep_del15`. Portanto, esse indicador identifica a ocorrência do atraso, mas não considera sua duração.

- **Aprovada em:** 09/12/2026

## D4. Voos cancelados e desviados

- **Decisão:** Os voos cancelados serão excluídos dos cálculos de pontualidade de partida e chegada. Os voos desviados serão excluídos da análise de pontualidade na chegada, mas poderão ser incluídos na análise de pontualidade na partida, desde que possuam o indicador `dep_del15` preenchido.

- **Justificativa:** Os voos desviados possuem informações de partida, mas não possuem informações válidas de chegada ao destino programado. Já os voos cancelados não representam voos efetivamente realizados e, por isso, serão excluídos das análises de pontualidade, mesmo quando apresentarem algum indicador de partida preenchido.

- **Alternativas consideradas:** Foi considerada a possibilidade de excluir os voos desviados de todas as análises de pontualidade. Essa alternativa foi descartada porque eles possuem informações válidas de partida, que podem contribuir para a análise.

- **Limitações:** A exclusão dos voos cancelados dos cálculos de pontualidade pode fazer com que companhias com taxas elevadas de cancelamento aparentem ter melhor pontualidade. Por isso, a taxa de cancelamento será analisada separadamente.

- **Aprovada em:** 11/12/2026

## D5. Taxa de atraso

- **Decisão:** A taxa de atraso será calculada dividindo a quantidade de voos com atraso de 15 minutos ou mais pelo total de voos válidos para cada análise. Para a chegada, será utilizado o indicador arr_del15, considerando apenas voos não cancelados e não desviados (cancelled == 0 e diverted == 0). Para a partida, será utilizado o indicador dep_del15, considerando todos os voos não cancelados (cancelled == 0), inclusive os desviados. Os valores ausentes não serão considerados como zero.

- **Justificativa:** A utilização dos numeradores e denominadores definidos permite calcular a proporção de voos atrasados em relação aos voos válidos de cada análise, evitando resultados distorcidos por registros sem informações adequadas.Na amostra analisada, todos os 491.116 voos não cancelados possuem o indicador dep_del15 preenchido, sem valores ausentes nesse grupo. Dessa forma, os voos desviados podem ser incluídos na análise de partida sem comprometer a disponibilidade desse indicador.

- **Alternativas consideradas:** Foram consideradas outras formas de calcular a taxa, como utilizar apenas a quantidade de voos atrasados, incluir todos os registros no denominador ou tratar valores ausentes como zero. Essas opções foram descartadas porque poderiam prejudicar a comparação entre grupos e gerar resultados incorretos.

- **Limitações:** A taxa representa a proporção de voos atrasados, mas não informa a duração dos atrasos. Um atraso de 15 minutos e outro de várias horas são contabilizados igualmente.

- **Aprovada em:** 11/12/2026

## D6. Cálculo da taxa de cancelamento

- **Decisão:** Calcular a taxa de cancelamento dividindo a quantidade de voos cancelados (`cancelled == 1`) pelo total de registros do grupo analisado, multiplicando o resultado por 100. No geral, o denominador será o total da amostra; por companhia aérea, será o total de registros daquela companhia; e, por aeroporto, será o total de registros atribuídos àquele aeroporto conforme a definição de operação adotada.

- **Justificativa:** Utilizar todos os registros do grupo como denominador permite medir a proporção de cancelamentos em relação ao total de operações registradas, incluindo voos cancelados e não cancelados.

- **Alternativas consideradas:** Foi considerada a possibilidade de utilizar somente os voos não cancelados como denominador. Essa alternativa foi descartada porque excluiria justamente os registros de cancelamento do total usado na comparação, deixando de representar a proporção de cancelamentos no conjunto analisado.

- **Limitações:** Taxas calculadas para grupos com poucos registros podem apresentar maior instabilidade e representar menos adequadamente o desempenho daquele grupo.

- **Aprovada em:** 11/12/2026

## D7. Movimentação dos aeroportos

- **Decisão:** A movimentação dos aeroportos será calculada somando a quantidade de partidas de um aeroporto com a quantidade de chegadas ao mesmo aeroporto. Será utilizado o indicador `origin` para identificar as partidas e `dest` para identificar as chegadas. Os voos cancelados serão excluídos da contagem. Os voos desviados serão mantidos na contagem de partidas, mas excluídos da contagem de chegadas.

- **Justificativa:** Considerar partidas e chegadas permite avaliar de forma mais completa a movimentação dos aeroportos. A exclusão dos voos cancelados e dos desviados da contagem de chegadas evita contabilizar operações que não foram concluídas no destino previsto.

- **Alternativas consideradas:** Foram consideradas as possibilidades de contabilizar somente partidas ou somente chegadas. Essas alternativas foram descartadas por apresentarem apenas uma parte da movimentação aeroportuária.

- **Limitações:** O resultado do cálculo não apresenta, por si só, a eficiência ou a qualidade dos serviços dos aeroportos e não informa a proporção dos voos atrasados.  

- **Aprovada em:** 10/12/2026

## D8. Comparação justa entre volumes diferentes

- **Decisão:** O calculo da comparação deverá apresentar o volume total de voos de cada companhia comparando a taxa de atraso e de cancelamentos.

- **Justificativa:** Utilizar somente a quantidade de atrasos ou cancelamentos pode gerar comparações injustas, pois companhias com maior volume de voos tendem a apresentar números absolutos maiores.

- **Alternativas consideradas:** Foram consideradas as alternativas de comparar somente as quantidades de atrasos e cancelamentos ou utilizar somente as taxas percentuais. Essas opções foram descartadas porque a primeira pode favorecer companhias com menor volume, enquanto a segunda pode esconder diferenças no tamanho das operações.

- **Limitações:** Companhias com volumes menores exigem cautela na interpretação dos percentuais, pois uma quantidade pequena de voos pode fazer com que poucos atrasos ou cancelamentos provoquem grandes variações nas taxas.

- **Aprovada em:** 11/12/2026

## D9. Tratamento de valores ausentes

Decisão: Os valores ausentes serão tratados individualmente, considerando o significado de cada coluna e a situação do voo. Não serão substituídos automaticamente por zero nem serão excluídas linhas indiscriminadamente.

Justificativa: A investigação identificou diferentes padrões de ausência. Em alguns campos, a falta de informação é esperada conforme a situação do voo; em outros, existem informações parciais que exigem cautela na interpretação.

Regras identificadas:

cancellation_reason e cancellation_code: manter ausentes nos voos não cancelados, pois essas informações não se aplicam a eles.

nas_delay, late_aircraft_delay, weather_delay, security_delay e carrier_delay: manter ausentes quando arr_del15 == 0. A investigação identificou ausência em todos esses registros e preenchimento nos voos com arr_del15 == 1. Não presumir que ausência significa zero minuto para cada causa.

arr_delay, air_time, arr_del15 e actual_elapsed_time: manter ausentes nos voos cancelados e desviados, pois não há informações de chegada ao destino programado.

dep_delay, dep_del15, dep_time, wheels_off e taxi_out: manter os valores ausentes. As ausências estão concentradas nos voos cancelados, mas existem registros com informações parciais de partida.

tail_number: manter os 1.162 valores ausentes identificados em voos cancelados, sem tentar atribuir identificações não disponíveis.

Alternativas consideradas: Foram consideradas a substituição geral dos valores ausentes por zero e a exclusão de todas as linhas com ausências. Essas alternativas foram descartadas por poderem gerar informações incorretas ou eliminar registros relevantes.

Entre os voos cancelados, 364 registros possuem dep_delay, dep_del15 e dep_time preenchidos. Portanto, a presença dessas informações não deve ser interpretada isoladamente como confirmação de que o voo foi realizado.

Limitações: A investigação identificou padrões de ausência, mas não explicou a origem de todas elas. Em especial, não foi possível determinar por que alguns voos cancelados apresentam informações parciais de partida ou identificação de aeronave. As conclusões devem ser limitadas às condições observadas na amostra.

Aprovada em: 11/12/2026

## D10. Critério de "melhor desempenho"

- **Decisão:** Comparar o desempenho das companhias aéreas considerando três indicadores: volume total de registros (total_registros), taxa de cancelamento e taxa de atraso na chegada (arr_del15). O volume incluirá todos os registros, inclusive voos cancelados e desviados.

- **Justificativa:** Utilizar o total de registros mantém coerência com o denominador da taxa de cancelamento (D6). Também permite avaliar os indicadores de desempenho considerando o porte de cada companhia.

- **Critério de interpretação:** As companhias serão comparadas considerando conjuntamente o volume de registros, a taxa de cancelamento e a taxa de atraso na chegada. As menores taxas indicarão melhor desempenho nos respectivos indicadores, enquanto o volume será utilizado para contextualizar a escala operacional de cada companhia na amostra. Companhias que apresentarem resultados favoráveis nos três aspectos poderão ser destacadas como referências de desempenho operacional dentro dos critérios analisados. Não será criada uma pontuação única para definir uma vencedora. Quando houver diferenças entre os indicadores, os pontos fortes e fracos de cada companhia serão apresentados separadamente.

- **Alternativas consideradas:** Foi testada a contagem incluindo e excluindo voos cancelados. A ordem das 14 companhias no ranking de volume não mudou. Optou-se por incluir todos os registros para facilitar a comparação entre o volume e a taxa de cancelamento.

- **Limitações:** O volume representa operações registradas na amostra, e não somente voos efetivamente realizados. Além disso, os indicadores utilizados não representam todos os aspectos da qualidade operacional de uma companhia aérea. Portanto, as conclusões serão restritas aos dados, ao período e aos critérios analisados. Os indicadores devem ser interpretados em conjunto, pois uma companhia pode apresentar grande volume de operações e, ao mesmo tempo, taxas elevadas de atraso ou cancelamento.

- **Aprovada em:** 10/12/2026

## D11. Comparação de atrasos entre aeroportos

- **Decisão:** Manter todos os aeroportos identificados na amostra, sem estabelecer um volume mínimo de voos para exclusão da análise. Apresentar a quantidade de voos junto à taxa de atraso de cada aeroporto, utilizando o volume como contexto para interpretar os resultados.

- **Justificativa:** Preservar todos os aeroportos permite manter a abrangência da análise e evitar a exclusão de localidades com menor movimentação. A apresentação conjunta do volume e da taxa permite identificar diferenças na quantidade de registros e interpretar os percentuais com maior cautela.

- **Alternativas consideradas:** Foram avaliados limites mínimos de 50, 100, 200, 500 e 1.000 voos. A aplicação desses limites excluiria uma quantidade significativa de aeroportos. Optou-se por não estabelecer um limite de exclusão, priorizando a preservação dos registros.

- **Limitações:** Aeroportos com poucos voos podem apresentar taxas de atraso mais instáveis, pois poucas ocorrências podem provocar grandes variações percentuais. Portanto, seus resultados devem ser interpretados com cautela.

- **Aprovada em:** 11/12/2026