# Proposal

## Why

A ementa (etapa 4.5) pede que o grupo mostre como o conteúdo de frequência do sinal muda ao longo do tempo. Para os temas de séries longas (F e G), o espectrograma pode ser substituído pela comparação do espectro de dois períodos diferentes da série. Isso responde a uma pergunta natural sobre o Sol: o ciclo solar foi sempre igual nos últimos 278 anos?

## What Changes

- Acrescentar a **Etapa 5** ao notebook `notebook/ciclo_solar.ipynb`, depois da Etapa 4.
- Dividir a série em duas metades de mesma duração (1749–1887 e 1887–2026), calcular o espectro de cada uma e mostrá-los sobrepostos.
- Comparar, numa tabela, o período e a amplitude do pico do ciclo em cada metade, junto com a resolução, e interpretar a diferença levando em conta a resolução (lição da Etapa 4).

## Capabilities

### New Capabilities
- `comparacao-epocas`: comparação do espectro das manchas solares em duas épocas da série, no lugar do espectrograma (etapa 4.5).

### Modified Capabilities
Nenhuma.

## Impact

- Só o notebook muda: novas células depois da Etapa 4 e a Figura 8 em `output/`.
- Sem novas dependências.
