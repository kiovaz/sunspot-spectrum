# resposta-pergunta Specification

## Purpose

Responder à pergunta do tema — qual o período do ciclo solar e com que resolução o espectro permite estimá-lo — com os valores obtidos, a incerteza vinda da resolução e a comparação com o valor publicado.

## Requirements

### Requirement: Período com incerteza da resolução
O notebook SHALL informar o período do ciclo solar a partir do maior pico do espectro da Etapa 3 e SHALL calcular a faixa de período correspondente a meio Δf para cada lado da frequência do pico.

#### Scenario: Valores impressos
- **WHEN** a Etapa 9 é executada
- **THEN** o notebook imprime a frequência do pico, Δf, o período estimado (≈ 11,1 anos) e a faixa de período (≈ 10,9 a 11,3 anos)

### Requirement: Comparação com o valor de referência
O notebook SHALL comparar o período estimado com o período publicado do ciclo solar (cerca de 11 anos) e SHALL dizer se o valor publicado está dentro da faixa obtida.

#### Scenario: Referência dentro da faixa
- **WHEN** a comparação é executada
- **THEN** o notebook informa a diferença entre o estimado e o publicado e se o publicado cai dentro da faixa de incerteza

### Requirement: Resposta final e limitações
O notebook SHALL terminar com a resposta à pergunta em texto, citando os números, e com as limitações da análise.

#### Scenario: Resposta escrita
- **WHEN** a seção final é lida
- **THEN** ela responde à pergunta com o período e a faixa, e lista as limitações (pico largo porque os ciclos variam de duração; incerteza limitada pela duração do registro)
