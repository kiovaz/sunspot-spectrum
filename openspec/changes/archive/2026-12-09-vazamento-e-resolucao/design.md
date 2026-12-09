# Design

## Context

Requisitos em `specs/vazamento-resolucao/spec.md`. O notebook já tem `manchas`, `fs = 12` e o cálculo de amplitude (Etapas 1 e 3). Valores medidos numa exploração prévia:
- Senoide de 11 anos, amplitude 50: com 110 anos o pico dá 50,0; com 104,5 anos dá 32,6 sem janela e 42,5 com Hann. Em 0,3 ciclo/ano o vazamento cai de cerca de −33 dB (sem janela) para −89 dB (com Hann).
- Manchas: Δf = 0,0036 (278 anos), 0,02 (50 anos), 0,045 (22 anos); com 50 anos o maior pico cai em 10,0 anos, porque os pontos vizinhos são 12,5 e 8,3 anos.

## Goals / Non-Goals

**Goals:**
- Mesmo ritmo das etapas anteriores e exemplos ligados ao Sol (senoide de "11 anos", não 50 Hz).
- Parâmetros que o professor pode pedir para mudar no topo das células (`periodo_senoide`, `anos_registro`, as durações da Parte B).

**Non-Goals:**
- Comparar outras janelas (Hamming, Blackman). A ementa pede só Hann.
- Escolher a janela usada nas etapas seguintes; a Etapa 3 continua sem janela.

## Decisions

- **Parte A com senoide sintética, não com as manchas.** A ementa permite os dois. Com a senoide a gente sabe a resposta certa (amplitude 50, período 11), então o vazamento fica evidente; nas manchas o efeito se mistura com o pico largo natural do ciclo. A alternativa (Hann nas manchas) dá diferença pequena e difícil de explicar.
- **110 × 104,5 anos**, imitando o slide 13 do material (50 Hz × 50,5 Hz): número inteiro de ciclos contra "meio ciclo a mais".
- **Hann com `np.hanning(N)` e normalização por `w.sum()`**, exatamente como no slide 29.
- **Escala em dB só na comparação com janela** (`20 * np.log10(A / amplitude)`), porque em escala linear o vazamento quase não aparece. É a mesma conta de dB que será usada no filtro (Etapa 7). Um `1e-12` evita log de zero, com comentário.
- **Parte B com as manchas reais**, cortando os últimos `anos` com `manchas_sem_media[-anos * fs:]`: é o tema e responde algo concreto (quanto o período fica impreciso). Um laço sobre `[278, 50, 22]` evita repetir o cálculo três vezes; é o único laço novo e tem 6 linhas.
- **Uma figura por parte** (sem subplots): Figura 5 (110 × 104,5 anos, linear), Figura 6 (sem × com Hann, dB), Figura 7 (três durações sobrepostas, zoom até 0,5 ciclo/ano).

## Risks / Trade-offs

- [O laço da Parte B recalcula o espectro dentro de um `for`] → é o mesmo cálculo da Etapa 3, linha por linha; o texto destaca isso.
- [Cortar os "últimos N anos" depende do fim da série] → o texto diz quais anos cada trecho cobre.
- [Escala em dB é um conceito novo] → uma frase explica: −20 dB = 10 vezes menor, −40 dB = 100 vezes (slide 22).
