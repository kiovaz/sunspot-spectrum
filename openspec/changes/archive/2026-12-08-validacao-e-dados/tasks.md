# Tasks

## 1. Estrutura do notebook

- [x] 1.1 Criar `notebook/ciclo_solar.ipynb` com título, uma célula de introdução (tema, pergunta, fonte dos dados) e a célula de imports (numpy, pandas, matplotlib); verificar que o notebook abre e a célula de imports roda sem erro

## 2. Etapa 4.1 — Validação com sinais conhecidos

- [x] 2.1 Etapa 4.1a: markdown explicando a SFTD; célula com x[n] (N₀ = 8), laço `for` calculando cₖ pela soma, `np.fft.fft(x)/8` e tabela com as duas colunas; verificar que a tabela tem 8 linhas, |cₖ| = 1 em k = 0, 1, 7 e 0,5 em k = 2, 6, e que a comparação imprime que as duas formas são iguais
- [x] 2.2 Etapa 4.1b: markdown explicando espectro unilateral e a normalização; célula com parâmetros no topo (fs = 1000, duração = 1 s), geração do sinal, `rfft`/`rfftfreq`, amplitude como no slide 28 e gráfico com eixos em Hz e unidade; verificar no gráfico os picos 2 em 0 Hz, 3 em 50 Hz e 1,5 em 120 Hz

## 3. Etapa 4.2 — Aquisição e descrição do sinal

- [x] 3.1 Markdown com a origem dos dados (SILSO) e o dicionário de colunas (tabela igual à de `docs/PROJECT.md`: nome no código, descrição, unidade, exemplo); célula que carrega o CSV com nomes de colunas em português, mostra as primeiras linhas, N e quantos valores -1 existem; verificar N = 3335 e 0 ausentes
- [x] 3.2 Célula que calcula e imprime fs = 12, N, T, Nyquist e Δf com unidades; markdown justificando com esses números (1/11 ciclo/ano < 6 ciclos/ano; quantos ciclos de 11 anos cabem em T); verificar os valores impressos (T ≈ 277,9 anos, Δf ≈ 0,0036 ciclo/ano)
- [x] 3.3 Célula com o gráfico da série no tempo (anos × manchas/mês), título e eixos com unidade; verificar que vai de 1749 a 2026

## 4. Verificação final

- [x] 4.1 Reiniciar o kernel e executar "Run All"; verificar que roda do início ao fim sem erro e que todas as figuras aparecem

## Workflow follow-up

- Revisar o notebook com o grupo antes de arquivar.
- Arquivar a mudança com `/openspec-archive-change` após a revisão.
