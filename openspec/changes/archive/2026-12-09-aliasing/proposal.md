# Proposal

## Why

A ementa (etapa 4.6) pede que o grupo justifique a taxa de amostragem do sinal, mostre o aliasing reduzindo a taxa sem filtro (prevendo antes onde o pico vai aparecer) e repita a redução com filtro antialiasing. É uma das perguntas mais prováveis na arguição e uma alteração que o professor pode pedir ao vivo (mudar a taxa).

## What Changes

- Acrescentar a **Etapa 6** ao notebook `notebook/ciclo_solar.ipynb`, depois da Etapa 5.
- **Parte A:** justificar fs = 12 amostras/ano pela maior frequência de interesse do tema.
- **Parte B:** reduzir a taxa tomando 1 amostra a cada 84 meses (uma medida a cada 7 anos), sem filtro, de modo que o ciclo de 11 anos fique acima da nova frequência de Nyquist; prever onde o pico falso vai aparecer e conferir no espectro.
- **Parte C:** repetir a redução com `scipy.signal.decimate` (filtro antialiasing) e comparar os dois espectros.

## Capabilities

### New Capabilities
- `amostragem-aliasing`: justificativa da taxa de amostragem e demonstração do aliasing, com e sem filtro antialiasing (etapa 4.6).

### Modified Capabilities
Nenhuma.

## Impact

- Só o notebook muda: novas células depois da Etapa 5 e a Figura 9 em `output/`.
- Primeiro uso do SciPy no notebook (`from scipy import signal`), já listado em `requirements.txt`.
