# Proposal

## Why

Antes de usar a FFT na série de manchas solares, o grupo precisa provar que o próprio código calcula o espectro certo (etapa 4.1 da ementa) e conhecer os dados que vai analisar (etapa 4.2). Todas as etapas seguintes (4.3 a 4.9) dependem dessas duas: sem a validação, um pico de "11 anos" poderia ser erro de código; sem fs, N, T e Δf, não dá para justificar a análise no relatório.

## What Changes

- Criar o notebook da entrega em `notebook/`, com a estrutura de etapas da ementa e uma explicação em markdown antes de cada célula de código.
- Etapa 4.1a: calcular os 8 coeficientes da SFTD de `x[n] = 1 + 2cos(πn/4) + sen(πn/2)` (N₀ = 8) com um laço, comparar com `np.fft.fft(x)/8` e mostrar os dois numa tabela.
- Etapa 4.1b: gerar `x(t) = 2 + 3cos(2π·50t) + 1,5sen(2π·120t)` com fs = 1000 Hz por 1 s, traçar o espectro de amplitude unilateral e conferir picos e amplitudes.
- Etapa 4.2: carregar `data/sunspots_monthly.csv`, informar origem, fs, N, T, Nyquist e Δf, justificar se bastam para a pergunta do tema e plotar a série no tempo.

## Capabilities

### New Capabilities
- `validacao-espectral`: conferência do cálculo do espectro com sinais de espectro conhecido (etapa 4.1).
- `descricao-sinal`: carga e descrição da série mensal de manchas solares, com parâmetros de amostragem e gráfico no tempo (etapa 4.2).

### Modified Capabilities
Nenhuma.

## Impact

- Novo arquivo: notebook em `notebook/`.
- Usa apenas NumPy, pandas e Matplotlib, já listados em `requirements.txt`.
- Lê `data/sunspots_monthly.csv` sem alterá-lo.
