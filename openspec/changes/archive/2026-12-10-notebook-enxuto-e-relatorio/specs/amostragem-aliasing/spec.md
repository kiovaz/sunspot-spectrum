# Spec Delta

## MODIFIED Requirements

### Requirement: Aliasing previsto e medido
O notebook SHALL reduzir a taxa tomando uma amostra a cada M meses sem filtrar, com M escolhido para que o ciclo de 11 anos fique acima da nova frequência de Nyquist, SHALL calcular antes onde o pico falso deve aparecer e SHALL conferir no espectro.

#### Scenario: Previsão antes da medida
- **WHEN** a Parte B é executada
- **THEN** o notebook imprime a nova taxa, a nova frequência de Nyquist e a frequência prevista do pico falso pela regra geral |f₀ − m·fs_nova|, com m inteiro que leva o resultado para a faixa de 0 a fs_nova/2, com o período correspondente em anos, antes de calcular o espectro

#### Scenario: Pico falso confirmado
- **WHEN** o espectro do sinal reduzido sem filtro é calculado
- **THEN** o maior pico aparece perto da frequência prevista (dentro do espaçamento entre pontos do espectro), e o notebook imprime frequência e período medidos
