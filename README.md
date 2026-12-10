# sunspot-spectrum

Análise espectral e filtragem da série mensal de manchas solares (SILSO, desde 1749) para estimar o período do ciclo solar (~11 anos).
Projeto 2 de Sinais e Sistemas (CESUPA 2026.2), Tema G.

## Setup
Requer Python 3.10 ou mais recente.

```bash
git clone https://github.com/kiovaz/sunspot-spectrum && cd sunspot-spectrum
python -m venv .venv
source .venv/Scripts/activate   # Windows (Git Bash) | Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
git config core.hooksPath .githooks   # ativa a validação de commits
jupyter notebook notebook/
```

## Estrutura
- `data/` — série mensal do [SILSO](https://www.sidc.be/SILSO/datafiles)
- `docs/` — ementa, material de apoio, [guia do projeto](docs/PROJECT.md) e [relatório técnico](docs/Relatorio_Ciclo_Solar.pdf)
- `notebook/` — notebook da entrega
- `openspec/` — specs e propostas de mudança

## Como contribuir
Branch `feature/<nome>` a partir da `develop`; commits no padrão `:emoji: tipo(escopo): descrição`. Detalhes no [guia](docs/PROJECT.md).

## Status
Notebook completo: as 9 etapas da ementa estão prontas e o notebook roda do início ao fim, salvando as 8 figuras em `output/` (uma por etapa, menos a Etapa 9). **Resultado:** o ciclo solar tem cerca de **11,1 anos** (entre 10,9 e 11,3 anos). O [relatório técnico](docs/Relatorio_Ciclo_Solar.pdf) está pronto. Faltam a apresentação e a entrega; veja as pendências no [guia](docs/PROJECT.md).
