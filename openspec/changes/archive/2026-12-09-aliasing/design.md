# Design

## Context

Requisitos em `specs/amostragem-aliasing/spec.md`. O notebook já tem `manchas`, `fs`, `N` e o cálculo de amplitude. Exploração prévia com M = 84 (uma amostra a cada 7 anos): fs_nova ≈ 0,143 amostra/ano, Nyquist ≈ 0,071 ciclo/ano, 40 amostras. Pico falso previsto: |1/11 − 0,143| ≈ 0,052 ciclo/ano (≈ 19,3 anos); medido em ≈ 0,054 ciclo/ano (≈ 18,7 anos), um ponto ao lado por causa da resolução. Com `signal.decimate(manchas, 84)` o pico falso desaparece; o maior pico restante é o lento, de ≈ 93 anos.

## Goals / Non-Goals

**Goals:**
- Seguir exatamente o slide 15 (onde o pico aparece) e o slide 29 (`x[::M]` e `decimate`).
- Exemplo ligado ao Sol: "e se só medíssemos as manchas a cada 7 anos?"

**Non-Goals:**
- Projetar o filtro antialiasing à mão (é o que `decimate` faz; o filtro do tema é a Etapa 7).

## Decisions

- **M = 84 meses (7 anos)**, numa variável no topo para o professor poder mudar ao vivo. Escolhido porque deixa o ciclo (0,091) acima da nova Nyquist (0,071) e o pico falso cai num período fácil de comparar (≈ 19 anos). Alternativa M = 96: o pico falso medido sai 2 pontos longe do previsto, mais difícil de explicar.
- **Previsão com a fórmula do slide 15** escrita no caso simples: `abs(f_ciclo - fs_nova)`, porque o ciclo está entre fs_nova/2 e fs_nova (a ementa: "o pico aparece em fs − f0").
- **`x[::M]` e `signal.decimate(x, M)`** exatamente como no slide 29. `from scipy import signal` entra na célula de imports do começo do notebook, junto com as outras bibliotecas, e a lista de bibliotecas ganha uma linha para o SciPy.
- **Espectro calculado em duas células curtas** (sem filtro e com filtro), repetindo o cálculo das etapas anteriores, e uma figura com os dois sobrepostos (Figura 9).

## Risks / Trade-offs

- [O pico falso medido (18,7 anos) não é exatamente o previsto (19,3)] → o texto explica com os pontos vizinhos do espectro, como na Etapa 5.
- [Com o filtro, o ciclo de 11 anos some do espectro reduzido] → é o comportamento correto e vira o ponto principal do "O que vimos": o filtro prefere apagar a disfarçar.
- [`decimate` com fator grande] → funciona com os dados (saída conferida na exploração); se o professor pedir outro M, a mesma chamada vale.
