# filtragem-sinal Specification

## Purpose

Aplicar o filtro passa-baixas projetado às manchas solares e verificar, no tempo e na frequência, que ele suaviza a série, preserva o ciclo de 11 anos e atende ao requisito de atenuação.

## Requirements

### Requirement: Escolha e aplicação do filtro
O notebook SHALL informar qual versão do filtro foi escolhida e por quê, SHALL aplicá-la às manchas solares nos dois sentidos e SHALL dizer, em texto, que a filtragem nos dois sentidos não atrasa o sinal, ao contrário da causal.

#### Scenario: Escolha justificada
- **WHEN** a abertura da Etapa 8 é lida
- **THEN** ela diz que a versão aplicada é o IIR da Etapa 7 e dá o motivo (ordem muito menor, com folga no requisito)

#### Scenario: Tipo de filtragem informado
- **WHEN** a Etapa 8 é lida
- **THEN** o texto diz que foi usada filtragem nos dois sentidos, que ela não atrasa o sinal e que só é possível porque a série já está toda gravada

### Requirement: Sinal no tempo antes e depois
O notebook SHALL mostrar o sinal original e o sinal filtrado no mesmo gráfico no tempo.

#### Scenario: Comparação no tempo
- **WHEN** a figura no tempo é exibida
- **THEN** o original e o filtrado aparecem sobrepostos, com legenda, eixos com unidade, numeração e arquivo salvo em `output/`, e o filtrado acompanha o original sem deslocamento

### Requirement: Espectro antes e depois
O notebook SHALL mostrar o espectro do sinal antes e depois da filtragem, sobrepostos, calculados com janela de Hann.

#### Scenario: Comparação na frequência
- **WHEN** a figura do espectro é exibida
- **THEN** os espectros antes e depois aparecem sobrepostos em dB, com a faixa de rejeição (a partir de 0,5 ciclo/ano) visivelmente rebaixada, eixos com unidade, numeração e arquivo salvo em `output/`

### Requirement: Atenuação medida e requisito conferido
O notebook SHALL medir a menor atenuação obtida na faixa de rejeição e SHALL dizer se o requisito foi atendido.

#### Scenario: Valores medidos
- **WHEN** a medição é executada
- **THEN** o notebook imprime a atenuação no pico do ciclo de 11 anos (que deve ser pequena, já que a filtragem nos dois sentidos dobra a variação na passagem), a menor atenuação na faixa de rejeição e se a atenuação mínima de 30 dB foi atingida
