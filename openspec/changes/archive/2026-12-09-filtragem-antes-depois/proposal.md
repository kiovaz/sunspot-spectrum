# Proposal

## Why

A ementa (etapa 4.8) pede que o grupo aplique a versão escolhida do filtro ao sinal do tema, mostre o sinal no tempo e o espectro antes e depois, sobrepostos, meça a atenuação obtida nas componentes que deviam ser removidas, confira o requisito e diga se usou filtragem causal ou nos dois sentidos, com o efeito no atraso. É a validação prática do filtro projetado na Etapa 7.

## What Changes

- Acrescentar a **Etapa 8** ao notebook `notebook/ciclo_solar.ipynb`, depois da Etapa 7.
- Escolher o IIR (ordem 4) e aplicá-lo às manchas nos dois sentidos (`sosfiltfilt`), explicando em texto por que isso não atrasa o sinal (slide 26).
- Mostrar o sinal no tempo e o espectro antes e depois, sobrepostos.
- Medir, com janela de Hann (Etapa 4), a menor atenuação obtida na faixa de rejeição e conferir o requisito.

## Capabilities

### New Capabilities
- `filtragem-sinal`: aplicação do filtro passa-baixas às manchas solares e validação do resultado no tempo e na frequência (etapa 4.8).

### Modified Capabilities
Nenhuma.

## Impact

- Só o notebook muda: novas células depois da Etapa 7 e as Figuras 12 e 13 em `output/`.
- Usa o filtro `sos` projetado na Etapa 7; sem novas dependências.
