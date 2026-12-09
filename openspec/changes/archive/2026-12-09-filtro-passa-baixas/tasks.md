# Tasks

## 1. Etapa 7 — Projeto do filtro

- [x] 1.1 Parte A: markdown com a ideia do filtro passa-baixas e os requisitos justificados pelo espectro (Etapa 3) e pela ementa; célula com as variáveis do requisito; verificar que os valores impressos são 0,2 / 0,5 ciclo/ano, 1 dB e 30 dB
- [x] 1.2 Parte B: células com `cheb1ord`/`cheby1` (IIR) e `kaiserord`/`firwin` (FIR) e impressão de ordem, número de coeficientes e atraso; markdown comparando as duas versões; verificar ordem 4, 63 coeficientes e atraso de 31 meses
- [x] 1.3 Parte C: Figura 10 (módulo em dB das duas versões com os limites marcados) e Figura 11 (fase), salvas em `output/`; célula com a verificação numérica do requisito para as duas; verificar pior rejeição ≈ 42,7 dB (IIR) e ≈ 32,0 dB (FIR) e passagem dentro de 1 dB
- [x] 1.4 Figura 12 com os polos do IIR no plano z e o círculo unitário (salva em `output/`); impressão de que todos têm módulo < 1; markdown "O que vimos" e conclusão ✅; verificar "Run All" sem erro

## Workflow follow-up

- Revisar o notebook com o grupo antes de arquivar.
- Arquivar a mudança com `/openspec-archive-change` após a revisão.
