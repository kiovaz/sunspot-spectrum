# vazamento-resolucao Specification

## Purpose

Mostrar, com exemplos ligados ao tema, por que o espectro vaza quando o registro não contém um número inteiro de ciclos, como a janela de Hann reduz esse vazamento e como a duração do registro limita a resolução em frequência.

## Requirements

### Requirement: Vazamento com número inteiro e não inteiro de ciclos
O notebook SHALL gerar uma senoide de período 11 anos e amplitude conhecida, amostrada 12 vezes por ano, em dois registros: um com número inteiro de ciclos e outro terminando no meio de um ciclo, e SHALL comparar os dois espectros.

#### Scenario: Registro com ciclos inteiros
- **WHEN** o espectro do registro de 110 anos (10 ciclos) é calculado
- **THEN** o pico tem a amplitude exata da senoide e praticamente não há energia nas outras frequências

#### Scenario: Registro terminando no meio de um ciclo
- **WHEN** o espectro do registro de 104,5 anos (9,5 ciclos) é calculado
- **THEN** o pico fica menor que a amplitude da senoide e a energia aparece espalhada pelas frequências vizinhas, e o notebook imprime as duas alturas de pico

### Requirement: Efeito da janela de Hann
O notebook SHALL calcular o espectro do registro com vazamento sem janela e com a janela de Hann, normalizando o caso com janela pela soma da janela, e SHALL mostrar os dois sobrepostos em escala de decibéis.

#### Scenario: Janela reduz o espalhamento
- **WHEN** a figura com os dois espectros em dB é exibida
- **THEN** longe do pico a curva com janela fica bem abaixo da curva sem janela, os eixos têm rótulo e unidade, e a figura é numerada e salva em `output/`

#### Scenario: Explicação da diferença
- **WHEN** a seção "O que vimos" da Parte A é lida
- **THEN** ela explica que o vazamento vem do "salto" entre o fim e o começo do registro e que a janela suaviza as bordas, citando os valores medidos

### Requirement: Resolução com registros mais curtos
O notebook SHALL calcular o espectro das manchas para registros de durações diferentes (série completa, últimos 50 anos e últimos 22 anos), informando a resolução Δf de cada um, e SHALL mostrar o efeito sobre o pico do ciclo solar.

#### Scenario: Picos mais largos com registro curto
- **WHEN** os espectros das três durações são exibidos
- **THEN** a figura mostra que o pico do ciclo fica mais largo quanto mais curto é o registro, com eixos rotulados, numeração e arquivo salvo em `output/`

#### Scenario: Precisão do período
- **WHEN** a tabela ou a saída impressa da Parte B é exibida
- **THEN** para cada duração aparecem Δf e o período do maior pico, e o texto explica que, com registro curto, os pontos do espectro ficam tão espaçados que o período só pode ser lido de forma grosseira
