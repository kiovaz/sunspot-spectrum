# Spec Delta

## MODIFIED Requirements

### Requirement: Atenuação medida e requisito conferido
O notebook SHALL medir a menor atenuação obtida na faixa de rejeição e SHALL dizer se o requisito foi atendido.

#### Scenario: Valores medidos
- **WHEN** a medição é executada
- **THEN** o notebook imprime a atenuação no pico do ciclo de 11 anos (que deve ser pequena, já que a filtragem nos dois sentidos dobra a variação na passagem), a menor atenuação na faixa de rejeição e se a atenuação mínima de 30 dB foi atingida
