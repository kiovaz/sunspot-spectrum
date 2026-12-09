# Guia do Projeto — sunspot-spectrum

## Objetivo
Projeto 2 de Sinais e Sistemas (CESUPA 2026.2) — **Análise espectral e filtragem de sinais, Tema G: Ciclo solar**. Requisitos completos em [ementa_projeto.pdf](ementa_projeto.pdf).

Pergunta a responder: **qual o período do ciclo de atividade solar, em anos, e com que resolução o espectro permite estimá-lo?** Comparar com o período publicado (~11 anos).

Filtro pedido: passa-baixas que suaviza a série mensal e mantém o ciclo de ~11 anos, com **≥ 30 dB de atenuação para períodos menores que 2 anos** (IIR e FIR).

## Fontes da verdade
1. `docs/` — ementa e material de apoio (a ementa prevalece em conflito)
2. `openspec/` — specs e mudanças em andamento
3. Este guia — convenções, roadmap e decisões

## Estrutura
```
data/       dados de entrada (CSV do SILSO)
docs/       ementa, material de apoio e este guia
notebook/   notebook da entrega (.ipynb)
openspec/   specs e propostas de mudança (OpenSpec)
.githooks/  hook que valida as mensagens de commit
output/     figuras geradas (ignorado pelo git)
```

## Dados
- Arquivo: [`data/sunspots_monthly.csv`](../data/sunspots_monthly.csv) (fonte: [SILSO / Royal Observatory of Belgium](https://www.sidc.be/SILSO/datafiles))
- Separador `;`, sem cabeçalho. Colunas:
  1. ano · 2. mês · 3. data fracionária · 4. média mensal de manchas · 5. desvio padrão · 6. nº de observações · 7. indicador provisório (0) / definitivo (1)
- Valores `-1` = dado ausente.
- Amostragem mensal: fs = 12 amostras/ano.

## Convenções
- **Código:** um único notebook em `notebook/`, Python 3.14 em `.venv/`, apenas NumPy, SciPy, Matplotlib e pandas ([requirements.txt](../requirements.txt)). Precisa rodar do início ao fim sem erro e gerar todas as figuras.
- **Explicável:** cada integrante deve explicar qualquer trecho na arguição, e o professor pede alterações ao vivo. Código simples, parâmetros em variáveis no topo de cada etapa.
- **Etapas:** seguir 4.1 a 4.9 da ementa, nesta ordem, no notebook e no relatório.
- **Branches:** `feature/<nome>` → `develop` (padrão) → `master` (versão final). Não existe `main`.
- **Commits:** padrão [iuricode/padroes-de-commits](https://github.com/iuricode/padroes-de-commits) (`:emoji: tipo(escopo): descrição`), validado pelo hook. Após clonar: `git config core.hooksPath .githooks`.
- **Mudanças:** toda funcionalidade nova começa com uma proposta OpenSpec (`/openspec-propose`).
- **Uso de IA:** permitido no código; registrar ferramenta e partes na seção "Uso de IA" do relatório.

## Entregáveis
- [ ] Notebook que roda do início ao fim (com os dados)
- [ ] Relatório técnico em PDF, 6–10 páginas, referências ABNT, seção "Uso de IA"
- [ ] Apresentação de 12 min + arguição (código executado ao vivo; todos falam)
- [ ] Envio no Google Classroom: pasta compactada com o nome do tema

## Roadmap
- [ ] Carregar e limpar os dados
- [ ] Plotar a série temporal
- [ ] Calcular o espectro (FFT / periodograma)
- [ ] Identificar o pico do ciclo solar e periodicidades secundárias
- [ ] Documentar os resultados

## Pendências
- Revisar o roadmap para seguir as etapas 4.1–4.9 da ementa
- Fixar versões no `requirements.txt` (`pip freeze`) depois de instalar
- Adicionar os integrantes do grupo como colaboradores no GitHub
- Definir proteção da `master` (exigir PR)

## Decisões
| Data | Decisão |
|------|---------|
| 2026-12-08 | Estrutura inicial do repositório |
| 2026-12-08 | Entrega em notebook Jupyter (`notebook/`) |
| 2026-12-08 | OpenSpec para planejar mudanças, artefatos em pt-BR |
| 2026-12-08 | Commits no padrão iuricode, validados por hook versionado |
| 2026-12-08 | Fluxo `develop` → `master`; sem `main` |
| 2026-12-08 | PDFs da disciplina versionados em `docs/` para o grupo |
