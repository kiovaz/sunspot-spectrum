# amostragem-aliasing Specification

## Purpose

Justificar a taxa de amostragem da série de manchas solares e mostrar o que acontece quando ela é reduzida demais: o aliasing sem filtro e a sua prevenção com filtro antialiasing.

## Requirements

### Requirement: Justificativa da taxa de amostragem
O notebook SHALL justificar fs = 12 amostras/ano comparando a frequência de Nyquist com a maior frequência de interesse do tema.

#### Scenario: Justificativa com números
- **WHEN** a Parte A da Etapa 6 é lida
- **THEN** ela compara Nyquist (6 ciclos/ano) com a frequência do ciclo solar (≈ 0,09 ciclo/ano) e com a maior frequência usada no filtro do tema (0,5 ciclo/ano, períodos de 2 anos)

### Requirement: Aliasing previsto e medido
O notebook SHALL reduzir a taxa tomando uma amostra a cada M meses sem filtrar, com M escolhido para que o ciclo de 11 anos fique acima da nova frequência de Nyquist, SHALL calcular antes onde o pico falso deve aparecer e SHALL conferir no espectro.

#### Scenario: Previsão antes da medida
- **WHEN** a Parte B é executada
- **THEN** o notebook imprime a nova taxa, a nova frequência de Nyquist e a frequência prevista do pico falso pela regra geral |f₀ − m·fs_nova|, com m inteiro que leva o resultado para a faixa de 0 a fs_nova/2, com o período correspondente em anos, antes de calcular o espectro

#### Scenario: Pico falso confirmado
- **WHEN** o espectro do sinal reduzido sem filtro é calculado
- **THEN** o maior pico aparece perto da frequência prevista (dentro do espaçamento entre pontos do espectro), e o notebook imprime frequência e período medidos

### Requirement: Redução com filtro antialiasing
O notebook SHALL reduzir a taxa pelo mesmo fator com filtro antialiasing e SHALL comparar os espectros com e sem filtro na mesma figura.

#### Scenario: Pico falso some com o filtro
- **WHEN** a figura da Etapa 6 é exibida
- **THEN** os espectros sem filtro e com filtro aparecem sobrepostos, com legenda, eixos com unidade, numeração e arquivo salvo em `output/`, e o pico falso não aparece no espectro com filtro

#### Scenario: Interpretação
- **WHEN** a seção "O que vimos" da Etapa 6 é lida
- **THEN** ela explica que sem filtro o ciclo de 11 anos aparece disfarçado como um ciclo falso de outro período, e que com filtro ele é removido em vez de disfarçado, porque não cabe na nova taxa
