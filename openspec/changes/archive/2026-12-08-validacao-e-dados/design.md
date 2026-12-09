# Design

## Context

Projeto greenfield: só existe `notebook/` vazio. Requisitos nas specs `validacao-espectral` e `descricao-sinal`. O código será executado e explicado ao vivo por estudantes, e o professor ensinou um estilo de código próprio (parte 05 do `docs/material_de_apoio.pdf`).

Dados observados em `data/sunspots_monthly.csv`: 3335 linhas (jan/1749 a nov/2026), nenhum valor ausente (-1) na coluna do sinal, 5 últimos meses provisórios.

## Goals / Non-Goals

**Goals:**
- Notebook que roda do início ao fim e que qualquer integrante consegue explicar linha a linha.
- Estrutura do notebook pronta para as etapas seguintes serem acrescentadas embaixo.

**Non-Goals:**
- Espectro dos dados reais, janela, filtro (etapas 4.3 a 4.9, próximas mudanças).
- Funções reutilizáveis, módulos `.py` ou testes automatizados separados.

## Decisions

- **Um notebook só, `notebook/ciclo_solar.ipynb`.** A ementa pede um código que gere todas as figuras; um arquivo é o mais simples de abrir na apresentação. Alternativa descartada: um notebook por etapa (mais arquivos, figuras espalhadas).
- **Código linear, sem funções.** O cálculo do espectro unilateral aparece escrito por extenso onde é usado, igual ao slide 28 (`A = np.abs(X)/N`, `A[1:] *= 2`, `if N % 2 == 0: A[-1] /= 2`). Repetir 4 linhas é mais fácil de explicar do que uma função. Alternativa descartada: função `espectro_amplitude()` — menos repetição, mas mais um conceito para explicar.
- **4.1a com laço `for` explícito** sobre k e n, como a ementa pede ("com um laço em Python"). Comparação impressa com `np.allclose`, e tabela feita com `pandas.DataFrame` (fica legível no notebook sem formatação manual).
- **4.1b usa `np.fft.rfft` e `rfftfreq`**, que já devolvem só de 0 a fs/2 em Hz (slide 8). O gráfico usa `plt.stem` ou `plt.plot` simples.
- **4.2 lê o CSV com `pandas.read_csv(sep=";", header=None, names=[...])`**, dando nomes em português às 7 colunas. Mais legível que `np.loadtxt` com índices de coluna.
- **Unidades da 4.2:** fs = 12 amostras/ano; Nyquist e Δf em ciclos/ano (decisão do projeto). Na 4.1 as unidades continuam em Hz, porque o sinal de teste da ementa é em segundos.
- **Meses provisórios mantidos.** São só 5 de 3335 e não mudam o ciclo de 11 anos; o notebook apenas cita isso.
- **Parâmetros no topo de cada etapa** (`fs`, `duracao`, frequências e amplitudes do teste) para alterações ao vivo pedidas pelo professor.

## Risks / Trade-offs

- [Código repetido do espectro em várias etapas] → aceito pela legibilidade; se mudar a normalização, mudar em todos os lugares (poucos).
- [Notebook salvo sem saídas ou com saídas desatualizadas] → executar "Run All" antes de cada commit do notebook.
- [`np.allclose` falhar por diferença numérica] → não deve acontecer (erro da ordem de 1e-15); se acontecer, indica erro no laço.
