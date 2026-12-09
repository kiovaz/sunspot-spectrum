# Tasks

## 1. Etapa 6 — Amostragem e aliasing

- [x] 1.1 Acrescentar `from scipy import signal` na célula de imports e o SciPy na lista de bibliotecas; markdown de abertura da Etapa 6 e Parte A (justificativa de fs com Nyquist = 6, ciclo ≈ 0,09 e filtro em 0,5 ciclo/ano); verificar que o notebook ainda roda do início
- [x] 1.2 Parte B: markdown com a ideia do aliasing (slide 15) e a previsão; célula com M = 84 que imprime fs_nova, Nyquist nova e o pico previsto (≈ 0,052 ciclo/ano, ≈ 19,3 anos); célula com `manchas[::M]` e o espectro; verificar pico medido ≈ 0,054 ciclo/ano (≈ 18,7 anos)
- [x] 1.3 Parte C: célula com `signal.decimate(manchas, M)` e o espectro; Figura 9 com os dois espectros sobrepostos (salva em `output/figura_9.png`); markdown "O que vimos" e conclusão ✅; verificar que o pico falso some com o filtro e "Run All" sem erro

## Workflow follow-up

- Revisar o notebook com o grupo antes de arquivar.
- Arquivar a mudança com `/openspec-archive-change` após a revisão.
