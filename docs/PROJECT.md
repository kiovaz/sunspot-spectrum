# Guia do Projeto — sunspot-spectrum

## Objetivo
Analisar a série mensal de manchas solares (SILSO, 1749–presente) no domínio da frequência para identificar o ciclo solar (~11 anos) e outras periodicidades.

## Dados
- Arquivo: `../data/sunspots_monthly.csv` (fonte: SILSO / Royal Observatory of Belgium)
- Separador `;`, sem cabeçalho. Colunas:
  1. ano · 2. mês · 3. data fracionária · 4. média mensal de manchas · 5. desvio padrão · 6. nº de observações · 7. indicador provisório (0) / definitivo (1)
- Valores `-1` = dado ausente.

## Convenções
- Python 3, ambiente em `../.venv`
- Branches: `develop` (padrão, integração do trabalho) → `master` (versão final/estável); features em `feature/<nome>` saindo da `develop`
- Gráficos e saídas geradas vão para `output/` (ignorado pelo git)

## Roadmap
- [ ] Carregar e limpar os dados
- [ ] Plotar a série temporal
- [ ] Calcular o espectro (FFT / periodograma)
- [ ] Identificar o pico do ciclo solar e periodicidades secundárias
- [ ] Documentar os resultados

## Decisões
| Data | Decisão |
|------|---------|
| 2026-12-08 | Estrutura inicial do repositório |
