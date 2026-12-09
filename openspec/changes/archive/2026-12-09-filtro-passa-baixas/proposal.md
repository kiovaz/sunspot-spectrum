# Proposal

## Why

A ementa (etapa 4.7) pede que o grupo escreva os requisitos do filtro do tema a partir do espectro, calcule a ordem mínima e projete duas versões (IIR e FIR), compare as duas e mostre a resposta em frequência com os limites do requisito e os polos do IIR. Para o Tema G, o filtro pedido é um passa-baixas que suaviza a série mensal e mantém o ciclo de ~11 anos, com pelo menos 30 dB de atenuação para períodos menores que 2 anos. É a etapa que mais pesa no código (0,4) e no relatório (0,4).

## What Changes

- Acrescentar a **Etapa 7** ao notebook `notebook/ciclo_solar.ipynb`, depois da Etapa 6.
- **Parte A — requisitos:** a partir do espectro da Etapa 3, definir passa-baixas com passagem até 0,2 ciclo/ano (períodos de 5 anos ou mais, variação máxima de 1 dB) e rejeição a partir de 0,5 ciclo/ano (períodos de 2 anos ou menos, atenuação mínima de 30 dB).
- **Parte B — projeto:** ordem mínima e projeto de um IIR Chebyshev I (`cheb1ord`, `cheby1`) e de um FIR com janela de Kaiser (`kaiserord`, `firwin`), comparando ordem, número de coeficientes e atraso.
- **Parte C — validação do projeto:** resposta em frequência (módulo em dB e fase) das duas versões com os limites do requisito marcados, e os polos do IIR no plano z dentro do círculo unitário.

## Capabilities

### New Capabilities
- `filtro-passa-baixas`: especificação, projeto e verificação do filtro passa-baixas do tema, nas versões IIR e FIR (etapa 4.7).

### Modified Capabilities
Nenhuma.

## Impact

- Só o notebook muda: novas células depois da Etapa 6 e as Figuras 10 a 12 em `output/`.
- Usa `scipy.signal`, já importado na Etapa 6. A aplicação do filtro ao sinal fica para a Etapa 8.
