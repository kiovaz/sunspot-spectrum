# Design

## Context

Requisitos em `specs/espectro-sinal/spec.md`. O notebook já tem `manchas` (série), `fs = 12` e `N` definidos na Etapa 2, e o cálculo de amplitude validado na Etapa 1 (Parte B). Valores observados numa exploração prévia dos dados: média ≈ 82,2 manchas; maior pico em 0,0900 ciclo/ano (11,12 anos, amplitude ≈ 42,9); outros máximos locais em 9,93, 92,6, 8,42, 9,26 e 21,4 anos.

## Goals / Non-Goals

**Goals:**
- Mesmo ritmo das etapas anteriores: ideia → o que esperamos → código curto → o que vimos.
- Código que repete, linha por linha, o cálculo de amplitude da Etapa 1, só trocando o sinal.

**Non-Goals:**
- Janela de Hann e registro mais curto (Etapa 4).
- Incerteza do período e comparação com o valor publicado (Etapa 9); aqui só se mostra o pico.

## Decisions

- **Variáveis próprias da etapa:** `manchas_sem_media`, `X`, `f`, `A`. Não reutiliza nomes da Etapa 1 (`*_teste`), para evitar a confusão encontrada na revisão.
- **Remoção da média com `manchas - manchas.mean()`**, como no slide 32 do material. O texto mostra o valor da média (≈ 82) contra o pico do ciclo (≈ 43) para justificar.
- **Achar os picos com um laço explícito** (`A[k] > A[k-1] and A[k] > A[k+1]`), em vez de `scipy.signal.find_peaks`. São 4 linhas que qualquer integrante explica, e a regra do projeto é usar só funções citadas na ementa/material. Depois, ordenar por amplitude e pegar os 5 maiores.
- **Período = 1 / frequência**, numa coluna da tabela (pandas DataFrame, como na Etapa 1).
- **Duas figuras em vez de uma com subplots:** Figura 3 com o espectro completo (0 a 6 ciclos/ano) e Figura 4 com `plt.xlim(0, 0.5)`. Subplots seriam mais um conceito para explicar.
- **Interpretação dos picos em markdown escrito, não gerado pelo código.** A ementa diz que a interpretação é do grupo; o texto proposto marca como "possível" o que não é certo (pico de ~21 anos).
- **Roteiro e conclusão:** a Etapa 2 termina dizendo "Próximo passo: Etapa 3"; a Etapa 3 termina com conclusão ✅ e aponta a Etapa 4.

## Risks / Trade-offs

- [O pico do ciclo não é uma linha fina: vários pontos vizinhos (9,9 a 11,6 anos) têm amplitude alta, porque a duração de cada ciclo varia] → explicar isso no "O que vimos"; é conteúdo útil para a arguição e para a Etapa 4.
- [Interpretações físicas (ciclo de Gleissberg, ~90 anos) vêm de conhecimento geral] → o texto marca o que é incerto; o grupo confirma com referência no relatório.
- [Top 5 é uma escolha arbitrária] → o número fica numa variável (`quantos_picos = 5`) no topo da célula.
