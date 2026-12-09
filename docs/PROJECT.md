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
output/     figuras salvas pelo notebook para o relatório (ignorado pelo git)
```

## Dados
- Arquivo: [`data/sunspots_monthly.csv`](../data/sunspots_monthly.csv) (fonte: [SILSO / Royal Observatory of Belgium](https://www.sidc.be/SILSO/datafiles)), baixado em 08/12/2026, série de jan/1749 a nov/2026 (os 5 últimos meses são provisórios)
- Separador `;`, sem cabeçalho. Valores `-1` = dado ausente.

| # | Nome no código | Descrição | Unidade | Exemplo |
|---|---|---|---|---|
| 1 | `ano` | Ano da medida | ano | 1749 |
| 2 | `mes` | Mês da medida | 1–12 | 1 |
| 3 | `data` | Data fracionária (meio do mês): ano + fração | ano | 1749.042 |
| 4 | `manchas` | **Sinal analisado:** número médio mensal de manchas solares | manchas (adimensional) | 96.7 |
| 5 | `desvio` | Desvio padrão das medidas diárias do mês | manchas | -1.0 (ausente nos anos antigos) |
| 6 | `n_obs` | Número de observações usadas no mês | contagem | -1 (ausente nos anos antigos) |
| 7 | `definitivo` | 1 = valor definitivo; 0 = provisório (pode ser revisado) | 0/1 | 1 |

Só as colunas `data` (tempo) e `manchas` (sinal) entram na análise.
- Amostragem mensal: fs = 12 amostras/ano.

## Convenções
- **Código:** um único notebook em `notebook/`, Python 3.14 em `.venv/`, apenas NumPy, SciPy, Matplotlib e pandas, com versões fixas em [requirements.txt](../requirements.txt). Precisa rodar do início ao fim sem erro e gerar todas as figuras.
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
- Adicionar os integrantes do grupo como colaboradores no GitHub
- Definir proteção da `master` (exigir PR)

## Notas para o relatório

### Pico de ~93 anos: ciclo de Gleissberg (Etapa 3)
- **O que é:** o ciclo de 11 anos não se repete sempre igual: há ciclos fortes (muitas manchas no pico) e fracos. A **força** dos ciclos de 11 anos também sobe e desce, num ritmo mais lento, de cerca de 80 a 100 anos. Esse ritmo foi notado pelo astrônomo alemão Wolfgang Gleissberg (meados do século XX) e leva o nome dele.
- **No nosso espectro:** é o pico de **92,6 anos** (amplitude ≈ 24 manchas). Na Figura 2 dá para ver a olho nu: ciclos fracos por volta de 1800–1830 e de 1900, fortes por volta de 1780 e de 1950–1990.
- **Por que é "possível", e não certo:** 278 anos de dados contêm só ~3 repetições de um ciclo de 90 anos. Nessa região do espectro cada ponto corresponde a um período muito diferente (o vizinho de 92,6 anos já é ~70 anos), então a estimativa é imprecisa. Na literatura o valor também varia bastante.
- **Como escrever:** "o pico de ~93 anos é compatível com o ciclo de Gleissberg, uma modulação de longo prazo da amplitude dos ciclos solares; com apenas ~3 repetições no registro, a estimativa é imprecisa".
- **Pendente:** achar uma fonte para citar em ABNT (procurar artigo de revisão sobre o ciclo de Gleissberg em *Solar Physics* ou *Living Reviews in Solar Physics*).

### Outros fatos a confirmar com fonte antes de citar
- Schwabe (1843) estimou o ciclo em ~10 anos; o valor de ~11 anos veio depois, com Rudolf Wolf.
- Mínimo de Dalton: por volta de 1790–1830 (as datas variam entre as fontes).
- Referência dos dados: SILSO, Royal Observatory of Belgium, série mensal. Acesso em: 8 dez. 2026.
- Período publicado do ciclo solar (~11 anos), usado na Etapa 9 como referência: achar a fonte para citar (por exemplo, a página do SILSO ou um artigo de revisão sobre o ciclo solar).

### Uso de IA (seção obrigatória do relatório)
- Registrar qual ferramenta foi usada e em quais partes (até agora: estrutura do repositório, código e textos do notebook). A interpretação dos resultados e o texto do relatório devem ser do grupo.

## Decisões
| Data | Decisão |
|------|---------|
| 2026-12-08 | Estrutura inicial do repositório |
| 2026-12-08 | Entrega em notebook Jupyter (`notebook/`) |
| 2026-12-08 | OpenSpec para planejar mudanças, artefatos em pt-BR |
| 2026-12-08 | Commits no padrão iuricode, validados por hook versionado |
| 2026-12-08 | Fluxo `develop` → `master`; sem `main` |
| 2026-12-08 | PDFs da disciplina versionados em `docs/` para o grupo |
