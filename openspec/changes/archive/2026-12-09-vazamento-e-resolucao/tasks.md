# Tasks

## 1. Etapa 4 — Parte A: vazamento e janela de Hann

- [x] 1.1 Markdown de abertura da Etapa 4 e da Parte A (a ideia e o que esperamos); célula que gera a senoide de 11 anos (amplitude 50, fs = 12) com 110 e com 104,5 anos e calcula os dois espectros; Figura 5 com os dois sobrepostos; verificar que imprime pico ≈ 50,0 (110 anos) e ≈ 32,6 (104,5 anos)
- [x] 1.2 Célula com a janela de Hann no registro de 104,5 anos (normalizado por `w.sum()`); Figura 6 em dB com e sem janela; markdown "O que vimos" explicando o salto nas bordas; verificar pico ≈ 42,5 com janela e a curva com janela bem abaixo longe do pico

## 2. Etapa 4 — Parte B: resolução

- [x] 2.1 Markdown da Parte B; célula com o laço sobre as durações (série completa, 50 e 22 anos) imprimindo Δf e o período do maior pico de cada uma; Figura 7 com os três espectros sobrepostos (zoom até 0,5 ciclo/ano); verificar Δf ≈ 0,0036 / 0,02 / 0,045 e picos mais largos nos registros curtos
- [x] 2.2 Markdown "O que vimos" da Parte B e conclusão ✅ da Etapa 4; verificar com "Run All" que o notebook roda do início ao fim sem erro e salva as Figuras 5 a 7

## Workflow follow-up

- Revisar o notebook com o grupo antes de arquivar.
- Arquivar a mudança com `/openspec-archive-change` após a revisão.
