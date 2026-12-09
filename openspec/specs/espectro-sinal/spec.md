# espectro-sinal Specification

## Purpose

Calcular o espectro de amplitude da série mensal de manchas solares e identificar os seus picos principais, para medir o ciclo solar e as demais periodicidades da série.

## Requirements

### Requirement: Remoção da média antes da FFT
O notebook SHALL subtrair a média da série de manchas antes de calcular o espectro e SHALL informar, em texto, que fez isso, o valor da média e por que ela esconderia os demais picos.

#### Scenario: Média removida e informada
- **WHEN** a Etapa 3 é executada
- **THEN** o notebook imprime o valor da média removida (cerca de 82 manchas) e o texto explica que ela apareceria como um pico em 0 ciclo/ano maior que o pico do ciclo solar

### Requirement: Espectro de amplitude em ciclos por ano
O notebook SHALL traçar o espectro de amplitude unilateral da série sem média, com o eixo de frequência em ciclos/ano de 0 a 6 (Nyquist) e a amplitude em manchas, normalizada como validado na Etapa 1.

#### Scenario: Espectro completo
- **WHEN** a figura do espectro completo é exibida
- **THEN** o eixo horizontal vai de 0 a 6 ciclos/ano, os dois eixos têm rótulo com unidade e a figura é numerada e salva em `output/`

#### Scenario: Ampliação da baixa frequência
- **WHEN** a figura ampliada é exibida
- **THEN** ela mostra só a faixa de baixa frequência (até 0,5 ciclo/ano), onde o pico do ciclo solar fica visível perto de 0,09 ciclo/ano, com rótulos, numeração e arquivo salvo em `output/`

### Requirement: Tabela dos picos principais
O notebook SHALL listar os picos principais do espectro (máximos locais de maior amplitude) numa tabela com frequência em ciclos/ano, período em anos e amplitude em manchas, ordenada da maior para a menor amplitude.

#### Scenario: Pico do ciclo solar no topo
- **WHEN** a tabela é exibida
- **THEN** o primeiro pico tem período entre 10 e 12 anos (cerca de 11,1 anos, frequência de cerca de 0,090 ciclo/ano) e é o de maior amplitude

#### Scenario: Picos são máximos locais
- **WHEN** a tabela é montada
- **THEN** cada pico listado é maior que os seus dois vizinhos no espectro, para que pontos vizinhos de um mesmo pico não se repitam na tabela

### Requirement: Interpretação dos picos
O notebook SHALL explicar, em texto, o que cada pico da tabela representa no fenômeno real, indicando quando a interpretação é incerta.

#### Scenario: Cada pico com significado
- **WHEN** a seção "O que vimos" da Etapa 3 é lida
- **THEN** cada pico da tabela tem uma explicação (por exemplo: ciclo de ~11 anos, variações na duração dos ciclos, ciclo longo de ~90 anos), com as incertas marcadas como possíveis
