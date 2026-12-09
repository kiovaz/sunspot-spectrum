# vazamento-resolucao Specification

## Purpose

Mostrar, com exemplos ligados ao tema, por que o espectro vaza quando o registro não contém um número inteiro de ciclos, como a janela de Hann reduz esse vazamento e como a duração do registro limita a resolução em frequência.

## Requirements

### Requirement: Efeito da janela de Hann
O notebook SHALL calcular o espectro do registro com vazamento sem janela e com a janela de Hann, normalizando o caso com janela pela soma da janela, e SHALL mostrar os dois sobrepostos em escala de decibéis.

#### Scenario: Janela reduz o espalhamento
- **WHEN** a figura com os dois espectros em dB é exibida
- **THEN** longe do pico a curva com janela fica bem abaixo da curva sem janela, os eixos têm rótulo e unidade, e a figura é numerada e salva em `output/`

#### Scenario: Explicação da diferença
- **WHEN** a seção "O que vimos" da Parte A é lida
- **THEN** ela explica que o vazamento vem do "salto" entre o fim e o começo do registro e que a janela suaviza as bordas, citando os valores medidos

### Requirement: Resolução com registros mais curtos
O notebook SHALL calcular o espectro das manchas para a série completa e para um registro mais curto (últimos 50 anos), informando a resolução Δf de cada um, e SHALL mostrar o efeito sobre o pico do ciclo solar.

#### Scenario: Picos mais largos com registro curto
- **WHEN** os espectros das duas durações são exibidos
- **THEN** a figura mostra que o pico do ciclo fica mais largo no registro curto, com eixos rotulados, numeração e arquivo salvo em `output/`

#### Scenario: Precisão do período
- **WHEN** a saída impressa da Parte B é exibida
- **THEN** para cada duração aparecem Δf e o período do maior pico, e o texto explica que, com registro curto, os pontos do espectro ficam tão espaçados que o período só pode ser lido de forma grosseira
