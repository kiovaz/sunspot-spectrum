# validacao-espectral Specification

## Purpose

Garantir que o cálculo do espectro usado no projeto está correto, comparando-o com sinais cujo espectro é conhecido antes de analisar o sinal do tema.

## Requirements

### Requirement: Coeficientes da SFTD comparados com a FFT
O notebook SHALL calcular os 8 coeficientes cₖ da SFTD de x[n] = 1 + 2cos(πn/4) + sen(πn/2), N₀ = 8, pela fórmula da soma, e compará-los com a FFT dividida por 8, numa tabela com os dois valores lado a lado para k = 0 a 7.

#### Scenario: Tabela com as duas formas
- **WHEN** a célula da etapa 4.1a é executada
- **THEN** o notebook mostra uma tabela com k, cₖ pela soma e cₖ pela FFT, com 8 linhas

#### Scenario: Valores esperados
- **WHEN** a tabela é exibida
- **THEN** |cₖ| vale 1 em k = 0, 1 e 7, vale 0,5 em k = 2 e 6, e 0 nos demais, nas duas colunas

#### Scenario: As duas formas coincidem
- **WHEN** a comparação é feita
- **THEN** o notebook imprime que os coeficientes pela soma e pela FFT são iguais (diferença numérica desprezível)

### Requirement: Espectro de amplitude de senoides conhecidas
O notebook SHALL gerar x(t) = 2 + 3cos(2π·50t) + 1,5sen(2π·120t) com fs = 1000 Hz durante 1 s e traçar o espectro de amplitude unilateral, com eixo em Hz e amplitude na unidade do sinal.

#### Scenario: Picos nas frequências e amplitudes certas
- **WHEN** a célula da etapa 4.1b é executada
- **THEN** o gráfico mostra picos de amplitude 2 em 0 Hz, 3 em 50 Hz e 1,5 em 120 Hz, e valores próximos de zero nas demais frequências

#### Scenario: Gráfico legível
- **WHEN** o espectro é exibido
- **THEN** o eixo horizontal está em Hz, de 0 a 500 Hz, os dois eixos têm rótulo e a figura é numerada (Figura 1) e salva em `output/`

### Requirement: Função única do espectro de amplitude
O notebook SHALL definir, na Parte B da Etapa 1, uma única função `espectro_amplitude(x, fs, janela=None)`, que devolve as frequências e o espectro de amplitude unilateral (normalizado por N, ou pela soma da janela quando houver janela), e SHALL usá-la em todos os espectros do notebook.

#### Scenario: Função explicada antes do uso
- **WHEN** a Parte B da Etapa 1 é lida
- **THEN** uma célula markdown explica os passos da função (`rfft`, `rfftfreq`, divisão por N ou pela soma da janela, multiplicação por 2 exceto em 0 e em fs/2) antes da célula que a define

#### Scenario: Validação da função
- **WHEN** a função é aplicada ao sinal de teste
- **THEN** o notebook imprime as amplitudes 2,00, 3,00 e 1,50 em 0, 50 e 120 Hz
