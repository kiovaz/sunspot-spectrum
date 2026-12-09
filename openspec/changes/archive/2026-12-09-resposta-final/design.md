# Design

## Context

Requisitos em `specs/resposta-pergunta/spec.md`. O notebook já tem `f`, `A` (espectro da Etapa 3), `df` (Etapa 2) e a tabela de picos. Valores esperados: pico em 0,0900 ciclo/ano, Δf ≈ 0,0036, período 11,12 anos, faixa 10,90 a 11,34 anos.

## Goals / Non-Goals

**Goals:**
- Resposta curta e verificável, só com o que já existe no notebook e no material (Δf, período = 1/f).

**Non-Goals:**
- Técnicas para refinar o pico (interpolação, zero-padding): não estão no material.
- Novas figuras.

## Decisions

- **Pico com `np.argmax(A)`** sobre o espectro da Etapa 3 (a média já foi removida, então o maior ponto é o ciclo).
- **Incerteza = meio Δf para cada lado:** a frequência verdadeira pode estar em qualquer lugar entre os pontos vizinhos do espectro, então até Δf/2 do ponto do pico. A faixa de período é `1 / (f_pico + df / 2)` a `1 / (f_pico - df / 2)`: só a relação período = 1/f aplicada às bordas, sem fórmula nova.
- **Referência: "cerca de 11 anos"**, o valor médio publicado do ciclo solar. A fonte para citar fica registrada nas notas do relatório em `docs/PROJECT.md`.
- **Resposta final em markdown**, citando os números impressos, e as limitações que vieram das Etapas 3, 4 e 5.

## Risks / Trade-offs

- [Definir a incerteza como ±Δf/2 é uma escolha (outras seriam ±Δf)] → o texto explica o raciocínio em uma frase com a "régua" das etapas anteriores; a ementa só pede "a incerteza que vem da resolução Δf".
