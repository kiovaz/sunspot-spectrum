# descricao-sinal Specification

## Purpose

Carregar a série mensal de manchas solares do SILSO e descrever seus parâmetros de amostragem, para justificar que ela permite responder à pergunta do tema.

## Requirements

### Requirement: Carga da série mensal
O notebook SHALL carregar `data/sunspots_monthly.csv` e usar como sinal a coluna da média mensal de manchas, com o tempo dado pela coluna de data fracionária, em anos.

#### Scenario: Série carregada
- **WHEN** a célula de carga é executada
- **THEN** o notebook mostra as primeiras linhas da tabela e o número de amostras lidas

#### Scenario: Dados ausentes
- **WHEN** a série é carregada
- **THEN** o notebook informa quantos valores ausentes (-1) existem na coluna do sinal

### Requirement: Dicionário de colunas
O notebook SHALL apresentar, antes da carga, uma tabela com as 7 colunas do CSV: o nome usado no código, a descrição, a unidade e um exemplo, indicando quais colunas entram na análise (tempo e sinal).

#### Scenario: Dicionário visível
- **WHEN** a seção da etapa 4.2 é lida
- **THEN** há uma tabela com 7 linhas, uma por coluna, com os mesmos nomes usados na carga do CSV, e as colunas de tempo e de sinal estão destacadas

### Requirement: Parâmetros de amostragem
O notebook SHALL informar a origem dos dados (SILSO, Observatório Real da Bélgica), fs em amostras por ano, N, a duração T em anos, a frequência de Nyquist e a resolução Δf, ambas em ciclos por ano.

#### Scenario: Valores impressos
- **WHEN** a célula de parâmetros é executada
- **THEN** o notebook imprime fs = 12 amostras/ano, N, T = N/fs anos, Nyquist = 6 ciclos/ano e Δf = 1/T ciclos/ano

### Requirement: Justificativa da amostragem
O notebook SHALL justificar, em texto, se fs e T bastam para estimar o ciclo de ~11 anos: a frequência do ciclo deve estar abaixo de Nyquist e o registro deve conter vários ciclos completos.

#### Scenario: Justificativa com números
- **WHEN** a seção da etapa 4.2 é lida
- **THEN** ela compara 1/11 ciclo/ano com Nyquist e informa quantos ciclos de 11 anos cabem em T, citando os valores calculados

### Requirement: Gráfico da série no tempo
O notebook SHALL traçar a série mensal ao longo do tempo, com o eixo horizontal em anos e o vertical em número médio mensal de manchas.

#### Scenario: Gráfico com eixos e unidades
- **WHEN** a célula do gráfico é executada
- **THEN** aparece a série de 1749 até o último mês disponível, com título e os dois eixos rotulados com unidade
