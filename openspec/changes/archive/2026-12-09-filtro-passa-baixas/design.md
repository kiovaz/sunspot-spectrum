# Design

## Context

Requisitos em `specs/filtro-passa-baixas/spec.md`. `fs = 12` e `signal` já existem no notebook. Exploração prévia com passagem até 0,2 e rejeição a partir de 0,5 ciclo/ano (1 dB / 30 dB):
- `cheb1ord` → ordem 4; pior atenuação na rejeição ≈ 42,7 dB; perda em 0,09 ciclo/ano ≈ 0,09 dB; maior |polo| ≈ 0,986.
- `kaiserord` → 63 coeficientes, atraso (63 − 1)/2 = 31 amostras = 31 meses; pior atenuação na rejeição ≈ 32,0 dB; variação na passagem ≤ 0,38 dB.

## Goals / Non-Goals

**Goals:**
- Seguir o slide 30 do material quase linha a linha (cheb1ord → cheby1 com `output="sos"`, sosfreqz, sos2zpk, kaiserord → firwin).
- Parâmetros do requisito em variáveis no topo (`f_passagem`, `f_rejeicao`, `variacao_passagem_dB`, `atenuacao_rejeicao_dB`), para alterações ao vivo.

**Non-Goals:**
- Aplicar o filtro ao sinal (Etapa 8).
- Butterworth (a ementa pede "Butterworth ou Chebyshev"; o material traz o código do Chebyshev).

## Decisions

- **Passagem até 0,2 ciclo/ano (5 anos).** Deixa o ciclo de 11 anos (0,09) e os picos de 8 a 12 anos (até ≈ 0,12) com folga na passagem; a transição de 0,2 a 0,5 mantém a ordem baixa. Alternativa 0,3: o ciclo cai na borda da ondulação de 1 dB do Chebyshev e o FIR precisa de ~94 coeficientes.
- **IIR Chebyshev I** (`cheb1ord`, `cheby1`), como no slide 30. `output="sos"` pelo motivo do slide (evita erro numérico).
- **FIR Kaiser** com `kaiserord(30, largura / (fs / 2))` e `firwin(numtaps, corte no meio da transição, window=("kaiser", beta), fs=fs)`, como no slide 30.
- **Atraso:** FIR de fase linear atrasa (numtaps − 1)/2 amostras para todas as frequências (slide 23); o IIR atrasa de forma diferente em cada frequência (slide 26), dito em texto, sem cálculo extra.
- **Resposta em frequência:** `sosfreqz` para o IIR e `freqz` para o FIR (ambos citados na ementa), módulo em dB com `20 * np.log10(np.abs(H))` e fase com `np.angle`, em graus, sem `np.unwrap` (não está no material e quase não muda o gráfico: os saltos depois de 0,5 ciclo/ano são reais, nos zeros do filtro). O texto explica os saltos. Limites marcados com `plt.plot` de segmentos horizontais. Uma figura para o módulo das duas versões (Figura 10) e uma para a fase (Figura 11).
- **Verificação numérica:** pior valor em dB na faixa de passagem e na de rejeição, com máscaras booleanas simples (`fH <= f_passagem`).
- **Polos:** `signal.sos2zpk(sos)` e `np.all(np.abs(p) < 1)` como no slide 30; plano z com o círculo desenhado por `np.cos`/`np.sin` e os polos com marcador "x" (Figura 12).

## Risks / Trade-offs

- [A fase aparece com saltos de ±180°] → o texto explica: até 0,2 ciclo/ano a fase do FIR é uma reta (fase linear, slide 23); o primeiro salto é o ângulo dando a volta; os saltos depois de 0,5 ficam na faixa já atenuada.
- [O FIR passa com pouca folga (32 dB contra 30 exigidos)] → é o comportamento esperado da janela de Kaiser projetada para o mínimo; está impresso.
- [Polos muito perto do círculo (≈ 0,986)] → estável, mas o texto comenta que estão perto da borda por causa da transição estreita em relação a fs.
