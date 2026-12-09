# Design

## Context

Requisitos em `specs/filtragem-sinal/spec.md`. Da Etapa 7 o notebook já tem `sos` (IIR Chebyshev I, ordem 4), `f_rejeicao` e `atenuacao_rejeicao_dB`; da Etapa 3, `manchas_sem_media`. Exploração prévia (série sem média, espectro com Hann):
- Nos dois sentidos (`sosfiltfilt`): menor atenuação na faixa de rejeição ≈ 85 dB (o dobro dos ≈ 43 dB do filtro, como diz o slide 26); pico do ciclo ≈ 52,6 → 52,6.
- Sem janela, a medida fica limitada a ≈ 33 dB pelo vazamento do próprio espectro (as baixas frequências fortes "vazam" para as altas), o que mascara o filtro.

## Goals / Non-Goals

**Goals:**
- Seguir o slide 26 (causal × nos dois sentidos) e o exemplo completo do slide 31 (espectro com Hann antes e depois, atenuação medida).

**Non-Goals:**
- Aplicar também o FIR (a ementa pede "a versão escolhida").
- Usar a série filtrada para responder à pergunta (Etapa 9 usa o espectro da Etapa 3).

## Decisions

- **Versão escolhida: IIR.** Ordem 4 contra 63 coeficientes, e folga maior na rejeição (≈ 43 contra ≈ 32 dB).
- **Só filtragem nos dois sentidos (`sosfiltfilt`)**, porque a série já está toda gravada e assim não há atraso (slide 26). A causal não é aplicada: a ementa só pede para informar o tipo usado, o que é feito em texto.
- **Filtrar `manchas_sem_media`** (o mesmo sinal da Etapa 3) e somar a média de volta só para o gráfico no tempo.
- **Gráfico no tempo da série inteira**, original e filtrado sobrepostos.
- **Espectro com janela de Hann** (`np.hanning`, normalizado por `w.sum()`, slide 29), justificando com a Etapa 4: sem janela, o vazamento esconde a atenuação real.
- **Medida da atenuação:** em cada frequência da faixa de rejeição, `20 * np.log10(A_depois / A_antes)`; reporta-se a pior (a menor atenuação). Mesma máscara booleana da Etapa 7 (`f >= f_rejeicao`).
- **Espectro em dB** no gráfico: `20 * np.log10(A + 1e-12)`, como nas Etapas 4 e 7.

## Risks / Trade-offs

- [A atenuação medida nos dois sentidos (≈ 85 dB) é muito maior que a do projeto (≈ 43 dB)] → explicado pelo slide 26: filtrar duas vezes dobra a atenuação em dB.
- [Justificar o uso da janela na medição] → é exatamente o assunto da Etapa 4; o texto mostra a ligação.
