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
- [x] Notebook que roda do início ao fim, com os dados (`notebook/ciclo_solar.ipynb`, figuras em `output/`)
- [ ] Relatório técnico em PDF, 6–10 páginas, referências ABNT, seção "Uso de IA"
- [ ] Apresentação de 12 min + arguição (código executado ao vivo; todos falam)
- [ ] Envio no Google Classroom: pasta compactada com o nome do tema (notebook + dados + relatório)

## Roadmap
Etapas do notebook (no notebook aparecem como "Etapa 1" a "Etapa 9"; entre parênteses, o item da ementa):
- [x] Etapa 1 (4.1) — Validação com sinais conhecidos: SFTD × FFT e espectro de 50/120 Hz (Figura 1)
- [x] Etapa 2 (4.2) — Dados: fs, N, T, Nyquist, Δf e gráfico da série (Figura 2)
- [x] Etapa 3 (4.3) — Espectro das manchas e tabela de picos: ciclo em ≈ 11,1 anos (Figuras 3 e 4)
- [x] Etapa 4 (4.4) — Vazamento e janela de Hann; resolução com registro de 50 anos (Figuras 5 e 6)
- [x] Etapa 5 (4.5) — Espectro de duas épocas, no lugar do espectrograma (Figura 7)
- [x] Etapa 6 (4.6) — Justificativa de fs e aliasing com e sem `decimate` (Figura 8)
- [x] Etapa 7 (4.7) — Filtro passa-baixas: IIR Chebyshev I ordem 4 e FIR Kaiser 63 coef.; módulo, fase e polos (Figuras 9 a 11)
- [x] Etapa 8 (4.8) — Filtro aplicado nos dois sentidos; atenuação medida ≈ 85 dB (Figuras 12 e 13)
- [x] Etapa 9 (4.9) — Resposta: 11,1 anos, faixa de 10,9 a 11,3 anos; publicado (~11) dentro da faixa
- [ ] Relatório em PDF
- [ ] Slides da apresentação (pasta `slides/`)
- [ ] Ensaio da apresentação com o código ao vivo
- [ ] Entrega no Classroom

## Pendências
**Relatório**
- Escrever o relatório (6–10 páginas) com: capa (título, tema, nomes completos), introdução (sinal e pergunta), dados e parâmetros de aquisição, resultados das etapas 4.1 a 4.9 com figuras numeradas e legendadas, conclusão (resposta e limitações) e referências em ABNT. A interpretação e o texto são do grupo (ementa, seção 7).
- Escrever a seção "Uso de IA": ferramenta usada e em quais partes (ver "Notas para o relatório" abaixo).
- Achar e citar as fontes listadas em "Notas para o relatório": ciclo de Gleissberg, Schwabe/Wolf, Mínimo de Dalton, período publicado (~11 anos) e a referência do SILSO.
- As figuras do relatório saem de `output/`, geradas pelo notebook (rodar "Run All" antes).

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
| 2026-12-09 | Notebook reescrito com narrativa (ideia → esperado → código → "O que vimos") e etapas nomeadas "Etapa 1" a "Etapa 9" |
| 2026-12-09 | Só técnicas do material de apoio e só o que a ementa pede em cada etapa |
| 2026-12-09 | Unidades em ciclos/ano; incerteza do período = ±Δf/2 |
| 2026-12-09 | Filtro aplicado: IIR Chebyshev I (ordem 4), nos dois sentidos (`sosfiltfilt`) |
