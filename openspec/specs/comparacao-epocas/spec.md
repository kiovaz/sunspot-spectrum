# comparacao-epocas Specification

## Purpose

Mostrar como o conteúdo de frequência da série de manchas solares muda ao longo do tempo, comparando o espectro de duas épocas da série, como alternativa ao espectrograma permitida pela ementa para séries longas.

## Requirements

### Requirement: Justificativa da troca do espectrograma
O notebook SHALL explicar, em texto, que a ementa permite substituir o espectrograma pela comparação de dois períodos para o Tema G e por que isso faz sentido para um ciclo de 11 anos.

#### Scenario: Motivo explicado
- **WHEN** a abertura da Etapa 5 é lida
- **THEN** ela diz que um espectrograma precisaria de trechos curtos, e que trechos curtos não têm resolução para um ciclo de 11 anos (ligando com a Etapa 4)

### Requirement: Espectro de duas épocas de mesma duração
O notebook SHALL dividir a série em duas metades com o mesmo número de amostras, informar os anos que cada uma cobre, remover a média de cada metade e traçar os dois espectros sobrepostos em ciclos/ano.

#### Scenario: Duas metades comparáveis
- **WHEN** a Etapa 5 é executada
- **THEN** o notebook imprime o intervalo de anos e a resolução Δf de cada metade, e as duas resoluções são iguais

#### Scenario: Figura sobreposta
- **WHEN** a figura da Etapa 5 é exibida
- **THEN** os dois espectros aparecem sobrepostos até 0,5 ciclo/ano, com legenda indicando a época, eixos com unidade, numeração e arquivo salvo em `output/`

### Requirement: Comparação do pico do ciclo
O notebook SHALL mostrar, para cada época, o período e a amplitude do maior pico e SHALL interpretar as diferenças considerando a resolução.

#### Scenario: Tabela das épocas
- **WHEN** a tabela de comparação é exibida
- **THEN** ela tem uma linha por época com anos cobertos, período do pico em anos e amplitude em manchas

#### Scenario: Interpretação honesta
- **WHEN** a seção "O que vimos" da Etapa 5 é lida
- **THEN** ela compara a diferença de período com o espaçamento entre os pontos vizinhos do espectro (Δf, como na Etapa 4) e diz o que a diferença de amplitude significa sobre a força dos ciclos em cada época
