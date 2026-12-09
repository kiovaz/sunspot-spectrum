# Proposal

## Why

O grupo decidiu manter no notebook só o que a ementa pede, para o código ficar simples de explicar. Na etapa 4.4 a ementa pede "comparar o espectro sem janela e com a janela de Hann" e "um registro mais curto"; a comparação extra entre um registro com ciclos inteiros e um com meio ciclo, e o segundo registro curto (22 anos), foram além disso.

## What Changes

- Remover a comparação entre o registro de 110 anos (ciclos inteiros) e o de 104,5 anos; a Parte A passa a usar só o registro de 104,5 anos, sem janela e com janela de Hann.
- A Parte B passa a comparar a série completa com um único registro curto (últimos 50 anos).
- As figuras seguintes do notebook são renumeradas (a antiga Figura 5 sai).

## Capabilities

### New Capabilities
Nenhuma.

### Modified Capabilities
- `vazamento-resolucao`: sai o requisito da comparação de ciclos inteiros × meio ciclo; o requisito de resolução passa a usar duas durações (série completa e 50 anos).

## Impact

- `notebook/ciclo_solar.ipynb`: Etapa 4 menor e figuras renumeradas (5 a 11).
