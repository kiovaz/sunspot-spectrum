# Proposal

## Why

O notebook foi revisado e enxugado pelo grupo (47 células, 8 figuras, uma por etapa) e o relatório técnico foi concluído. As specs e a documentação ainda descreviam a versão anterior (13 figuras, dicionário de colunas em tabela, previsão de aliasing só com |f − fs_nova|, Python 3.14 com versões fixas).

## What Changes

- Notebook substituído pela versão revisada: uma figura por etapa (Figuras 1 a 8), função única `espectro_amplitude` usada em todos os espectros, previsão de aliasing pela regra geral |f₀ − m·fs| (slide 15) e número de coeficientes do IIR na tabela de comparação.
- Relatório técnico adicionado em `docs/Relatorio_Ciclo_Solar.pdf` (10 páginas).
- `requirements.txt` com versões mínimas; README e guia pedem Python 3.10 ou mais recente.
- README, `docs/PROJECT.md` e `CLAUDE.md` atualizados (relatório concluído, figuras renumeradas, exceção da função `espectro_amplitude`).

## Capabilities

### New Capabilities
Nenhuma.

### Modified Capabilities
- `validacao-espectral`: novo requisito da função única `espectro_amplitude`.
- `descricao-sinal`: o dicionário de colunas em tabela sai do notebook (fica em `docs/PROJECT.md`); a carga imprime meses lidos, ausentes e provisórios.
- `amostragem-aliasing`: previsão pela regra geral |f₀ − m·fs_nova|.
- `espectro-sinal`: espectro completo e ampliado viram os painéis (a) e (b) da Figura 3.
- `filtro-passa-baixas`: tabela com ordem e coeficientes das duas versões; módulo, fase e polos nos painéis da Figura 7.
- `filtragem-sinal`: o notebook também mede a atenuação no pico do ciclo.

## Impact

- `notebook/ciclo_solar.ipynb`, `docs/Relatorio_Ciclo_Solar.pdf`, `requirements.txt`, `README.md`, `docs/PROJECT.md`, `CLAUDE.md` e as specs listadas acima.
