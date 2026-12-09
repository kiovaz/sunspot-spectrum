# Spec Delta

## REMOVED Requirements

### Requirement: Vazamento com número inteiro e não inteiro de ciclos
**Reason**: A ementa pede só a comparação sem janela × com janela de Hann; a comparação de ciclos inteiros × meio ciclo era um extra.
**Migration**: O vazamento é mostrado direto no registro de 104,5 anos, comparando o espectro sem janela e com janela de Hann.

## MODIFIED Requirements

### Requirement: Resolução com registros mais curtos
O notebook SHALL calcular o espectro das manchas para a série completa e para um registro mais curto (últimos 50 anos), informando a resolução Δf de cada um, e SHALL mostrar o efeito sobre o pico do ciclo solar.

#### Scenario: Picos mais largos com registro curto
- **WHEN** os espectros das duas durações são exibidos
- **THEN** a figura mostra que o pico do ciclo fica mais largo no registro curto, com eixos rotulados, numeração e arquivo salvo em `output/`

#### Scenario: Precisão do período
- **WHEN** a saída impressa da Parte B é exibida
- **THEN** para cada duração aparecem Δf e o período do maior pico, e o texto explica que, com registro curto, os pontos do espectro ficam tão espaçados que o período só pode ser lido de forma grosseira
