# Spec Delta

## MODIFIED Requirements

### Requirement: Espectro de amplitude em ciclos por ano
O notebook SHALL traçar o espectro de amplitude unilateral da série sem média, com o eixo de frequência em ciclos/ano de 0 a 6 (Nyquist) e a amplitude em manchas, normalizada como validado na Etapa 1.

#### Scenario: Espectro completo
- **WHEN** a figura do espectro completo é exibida
- **THEN** o painel (a) da Figura 3 vai de 0 a 6 ciclos/ano, os dois eixos têm rótulo com unidade e a figura é salva em `output/`

#### Scenario: Ampliação da baixa frequência
- **WHEN** a figura ampliada é exibida
- **THEN** o painel (b) da Figura 3 mostra só a faixa de baixa frequência (até 0,5 ciclo/ano), onde o pico do ciclo solar fica visível perto de 0,09 ciclo/ano, com rótulos
