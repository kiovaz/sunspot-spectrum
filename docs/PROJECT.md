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
docs/       ementa, material de apoio, este guia e o relatório (Relatorio_Ciclo_Solar.pdf)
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
- **Código:** um único notebook em `notebook/`, Python 3.10 ou mais recente em `.venv/`, apenas NumPy, SciPy, Matplotlib e pandas, com versões mínimas em [requirements.txt](../requirements.txt). Precisa rodar do início ao fim sem erro e gerar todas as figuras.
- **Explicável:** cada integrante deve explicar qualquer trecho na arguição, e o professor pede alterações ao vivo. Código simples, parâmetros em variáveis no topo de cada etapa.
- **Etapas:** seguir 4.1 a 4.9 da ementa, nesta ordem, no notebook e no relatório.
- **Branches:** `feature/<nome>` → `develop` (padrão) → `master` (versão final). Não existe `main`.
- **Commits:** padrão [iuricode/padroes-de-commits](https://github.com/iuricode/padroes-de-commits) (`:emoji: tipo(escopo): descrição`), validado pelo hook. Após clonar: `git config core.hooksPath .githooks`.
- **Mudanças:** toda funcionalidade nova começa com uma proposta OpenSpec (`/openspec-propose`).
- **Uso de IA:** permitido no código; registrar ferramenta e partes na seção "Uso de IA" do relatório.

## Entregáveis
- [x] Notebook que roda do início ao fim, com os dados (`notebook/ciclo_solar.ipynb`, figuras em `output/`)
- [x] Relatório técnico em PDF, 6–10 páginas, referências ABNT, seção "Uso de IA" ([Relatorio_Ciclo_Solar.pdf](Relatorio_Ciclo_Solar.pdf))
- [ ] Apresentação de 12 min + arguição (código executado ao vivo; todos falam)
- [ ] Envio no Google Classroom: pasta compactada com o nome do tema (notebook + dados + relatório)

## Roadmap
Etapas do notebook (no notebook aparecem como "Etapa 1" a "Etapa 9"; entre parênteses, o item da ementa):
- [x] Etapa 1 (4.1) — Validação com sinais conhecidos: SFTD × FFT e espectro de 50/120 Hz (Figura 1)
- [x] Etapa 2 (4.2) — Dados: fs, N, T, Nyquist, Δf e gráfico da série (Figura 2)
- [x] Etapa 3 (4.3) — Espectro das manchas e tabela de picos: ciclo em ≈ 11,1 anos (Figura 3)
- [x] Etapa 4 (4.4) — Vazamento e janela de Hann; resolução com registro de 50 anos (Figura 4)
- [x] Etapa 5 (4.5) — Espectro de duas épocas, no lugar do espectrograma (Figura 5)
- [x] Etapa 6 (4.6) — Justificativa de fs e aliasing com e sem `decimate` (Figura 6)
- [x] Etapa 7 (4.7) — Filtro passa-baixas: IIR Chebyshev I ordem 4 e FIR Kaiser 63 coef.; módulo, fase e polos (Figura 7)
- [x] Etapa 8 (4.8) — Filtro aplicado nos dois sentidos; atenuação medida ≈ 85 dB (Figura 8)
- [x] Etapa 9 (4.9) — Resposta: 11,1 anos, faixa de 10,9 a 11,3 anos; publicado (~11) dentro da faixa
- [x] Relatório em PDF (10 páginas, figuras 1 a 8 do notebook)
- [ ] Slides da apresentação (pasta `slides/`)
- [ ] Ensaio da apresentação com o código ao vivo
- [ ] Entrega no Classroom

## Pendências
**Relatório** — concluído ([Relatorio_Ciclo_Solar.pdf](Relatorio_Ciclo_Solar.pdf)). Se o notebook mudar, gerar as figuras de novo ("Run All") e atualizar o relatório.

**Apresentação**
- Montar os slides (12 min, eixos e unidades legíveis, divisão da fala entre todos).
- Ensaiar a execução ao vivo e as alterações que o professor pode pedir: duração do registro, janela, taxa de amostragem (`M` da Etapa 6) e frequências de corte do filtro (`f_passagem`, `f_rejeicao` da Etapa 7).
- Cada integrante deve conseguir explicar qualquer trecho do código e um conceito do projeto (arguição individual).

**Entrega**
- Compactar notebook, dados e relatório numa pasta com o nome do tema e enviar no Classroom (um integrante).

**Repositório**
- Adicionar os integrantes do grupo como colaboradores no GitHub.
- Definir proteção da `master` (exigir PR).
- Fazer o merge da `develop` na `master` quando o grupo considerar a versão final.

## Notas para o relatório

### Pico de ~93 anos: ciclo de Gleissberg (Etapa 3)
- **O que é:** o ciclo de 11 anos não se repete sempre igual: há ciclos fortes (muitas manchas no pico) e fracos. A **força** dos ciclos de 11 anos também sobe e desce, num ritmo mais lento, de cerca de 80 a 100 anos. Esse ritmo foi notado pelo astrônomo alemão Wolfgang Gleissberg (meados do século XX) e leva o nome dele.
- **No nosso espectro:** é o pico de **92,6 anos** (amplitude ≈ 24 manchas). Na Figura 2 dá para ver a olho nu: ciclos fracos por volta de 1800–1830 e de 1900, fortes por volta de 1780 e de 1950–1990.
- **Por que é "possível", e não certo:** 278 anos de dados contêm só ~3 repetições de um ciclo de 90 anos. Nessa região do espectro cada ponto corresponde a um período muito diferente (o vizinho de 92,6 anos já é ~70 anos), então a estimativa é imprecisa. Na literatura o valor também varia bastante.
- **Como escrever:** "o pico de ~93 anos é compatível com o ciclo de Gleissberg, uma modulação de longo prazo da amplitude dos ciclos solares; com apenas ~3 repetições no registro, a estimativa é imprecisa".
- **Fonte:** o relatório menciona o ciclo de Gleissberg sem citação; HATHAWAY (2015), já nas referências, trata do assunto e pode ser citado.

### Outros fatos e fontes (situação no relatório)
- Schwabe (1843) e Rudolf Wolf: não foram citados no relatório (o notebook menciona "ciclo de Schwabe" sem fonte).
- Mínimo de Dalton (1790–1830): citado com HATHAWAY (2015).
- Dados: SILSO WORLD DATA CENTER (2026) e CLETTE; LEFÈVRE (2016), citados.
- Período publicado (~11 anos), usado na Etapa 9: citado com HATHAWAY (2015).

### Uso de IA (seção obrigatória do relatório)
- Seção 5 do relatório: Claude (Anthropic) no repositório, no código e nos textos do notebook e na redação e formatação do relatório. A ementa (seção 7) diz que a interpretação dos resultados e o texto do relatório são do grupo.

## Decisões
| Data | Decisão |
|------|---------|
| 2026-12-08 | Estrutura inicial do repositório |
| 2026-12-08 | Entrega em notebook Jupyter (`notebook/`) |
| 2026-12-08 | OpenSpec para planejar mudanças, artefatos em pt-BR |
| 2026-12-08 | Commits no padrão iuricode, validados por hook versionado |
| 2026-12-08 | Fluxo `develop` → `master`; sem `main` |
| 2026-12-08 | PDFs da disciplina versionados em `docs/` para o grupo |
| 2026-12-09 | Notebook reescrito com narrativa (ideia → esperado → código → "O que vimos") e etapas nomeadas "Etapa 1" a "Etapa 9" |
| 2026-12-09 | Só técnicas do material de apoio e só o que a ementa pede em cada etapa |
| 2026-12-09 | Unidades em ciclos/ano; incerteza do período = ±Δf/2 |
| 2026-12-09 | Filtro aplicado: IIR Chebyshev I (ordem 4), nos dois sentidos (`sosfiltfilt`) |
| 2026-12-09 | Notebook enxuto (47 células, 8 figuras, uma por etapa): função única `espectro_amplitude`; previsão de aliasing pela regra geral do slide 15; nº de coeficientes do IIR na comparação |
| 2026-12-09 | Relatório técnico concluído (`docs/Relatorio_Ciclo_Solar.pdf`, 10 páginas) |
