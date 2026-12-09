# Proposal

## Why

As etapas 1 e 2 já validaram o cálculo do espectro e descreveram os dados. Falta o passo central do trabalho (etapa 4.3 da ementa): calcular o espectro das manchas solares e mostrar, com números, o pico do ciclo de ~11 anos. As etapas 4 a 9 (janela, resolução, filtro e resposta final) partem desse espectro.

## What Changes

- Acrescentar a **Etapa 3** ao notebook `notebook/ciclo_solar.ipynb`, depois da Etapa 2.
- Remover a média da série antes da FFT e explicar por quê (sem isso, o pico em 0 ciclo/ano esconde os demais).
- Traçar o espectro de amplitude unilateral em ciclos/ano, com amplitude em manchas: a faixa completa e uma ampliação da região de baixa frequência, onde estão os picos.
- Montar a tabela dos picos principais com frequência, período em anos e amplitude, e um texto dizendo o que cada pico representa no Sol.

## Capabilities

### New Capabilities
- `espectro-sinal`: espectro de amplitude da série de manchas solares e identificação dos seus picos principais (etapa 4.3).

### Modified Capabilities
Nenhuma.

## Impact

- Só o notebook `notebook/ciclo_solar.ipynb` muda: novas células ao final, depois da Etapa 2.
- Novas figuras salvas em `output/` (Figuras 3 e 4).
- Sem novas dependências: NumPy, pandas e Matplotlib, já instalados.
