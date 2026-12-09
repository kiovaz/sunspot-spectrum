# Proposal

## Why

A Etapa 3 mostrou o pico do ciclo solar, mas a ementa (etapa 4.4) pede que o grupo entenda dois efeitos que mudam a forma desse pico: o **vazamento espectral** (e como a janela de Hann o reduz) e a **resolução**, que piora quando o registro é mais curto. Os dois são perguntas prováveis na arguição e o professor pode pedir para mudar a janela ou a duração ao vivo.

## What Changes

- Acrescentar a **Etapa 4** ao notebook `notebook/ciclo_solar.ipynb`, depois da Etapa 3.
- **Parte A — vazamento e janela:** com uma senoide sintética de período 11 anos (amostrada por mês, como as manchas), comparar um registro com número inteiro de ciclos (110 anos, sem vazamento) com um registro que termina no meio de um ciclo (104,5 anos, com vazamento); depois aplicar a janela de Hann no segundo e mostrar a melhora.
- **Parte B — resolução:** calcular o espectro das manchas com registros cada vez mais curtos (série completa, últimos 50 e últimos 22 anos) e mostrar que os picos ficam mais largos e o período fica menos preciso.

## Capabilities

### New Capabilities
- `vazamento-resolucao`: demonstração do vazamento espectral, do efeito da janela de Hann e do efeito da duração do registro sobre a resolução (etapa 4.4).

### Modified Capabilities
Nenhuma.

## Impact

- Só o notebook muda: novas células depois da Etapa 3 e novas figuras em `output/` (Figuras 5 a 7).
- Sem novas dependências (`np.hanning` é do NumPy).
