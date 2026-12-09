# Design

## Context

Requisitos em `specs/comparacao-epocas/spec.md`. O notebook já tem `manchas`, `tempo`, `fs` e o cálculo de amplitude. Exploração prévia: metades de 1668 e 1667 amostras (~139 anos cada, Δf ≈ 0,0072 ciclo/ano). Primeira metade (1749–1888): pico em 11,58 anos, amplitude ≈ 40. Segunda metade (1888–2026): pico em 10,69 anos, amplitude ≈ 73. Os pontos vizinhos do pico de cada metade ficam a cerca de 1 ano de distância em período, a mesma ordem da diferença entre as metades.

## Goals / Non-Goals

**Goals:**
- Comparação justa (mesma duração → mesma régua) e interpretação que respeita a resolução.

**Non-Goals:**
- Espectrograma de verdade (`scipy.signal.spectrogram`): a ementa dispensa para o Tema G e ele não teria resolução útil.
- Mais de duas épocas.

## Decisions

- **Duas metades iguais em vez de dois séculos fixos.** Usam a série toda e têm exatamente a mesma resolução. Alternativa: 1800–1900 × 1900–2000 (mesma duração também, mas joga fora 78 anos).
- **Corte por índice (`N // 2`)**, não por ano: garante o mesmo número de amostras; os anos de cada metade são impressos a partir de `tempo`.
- **Cálculo do espectro dentro de um laço sobre as duas metades**, igual ao laço da Etapa 4, Parte B (mesmo padrão, nada novo para explicar). Cada metade tira a própria média.
- **Tabela com pandas**, uma linha por época, montada a partir de listas preenchidas no laço.
- **Só técnicas do material de apoio e da ementa.** Para julgar a diferença de período, o notebook imprime o período dos dois pontos vizinhos do pico (`1 / f[k-1]` e `1 / f[k+1]`), lendo o próprio eixo do espectro, como na Etapa 4. Nenhuma fórmula nova.

## Risks / Trade-offs

- [Leitura física da diferença de amplitude (ciclos mais fortes no século XX)] → afirmação baseada só no próprio espectro e na Figura 2; sem nomes ou datas externas.
