# sunspot-spectrum

Análise espectral da série mensal de manchas solares (SILSO, desde 1749) para encontrar o ciclo solar de ~11 anos.

## Setup
```bash
python -m venv .venv
source .venv/Scripts/activate   # Windows (Git Bash) | Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
git config core.hooksPath .githooks   # ativa a validação de commits
```

## Dados
`data/sunspots_monthly.csv` — [SILSO, Royal Observatory of Belgium](https://www.sidc.be/SILSO/datafiles). Formato descrito em [PROJECT.md](docs/PROJECT.md).

## Status
Em andamento — veja o roadmap em [PROJECT.md](docs/PROJECT.md).
