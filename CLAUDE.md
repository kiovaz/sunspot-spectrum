# CLAUDE.md

## Fontes da verdade
Consulte antes de decidir qualquer coisa; nada fora delas define requisitos.
1. `docs/` — ementa (`ementa_projeto.pdf`) e material de apoio do professor. Em conflito, a ementa prevalece.
2. `openspec/` — specs (`specs/`) e mudanças em andamento (`changes/`). Toda funcionalidade nova passa por uma proposta OpenSpec.
3. `docs/PROJECT.md` — guia do projeto: convenções, roadmap e decisões. Registre novas decisões na tabela.

Se encontrar divergência entre elas, aponte e pergunte em vez de escolher sozinho.

## Commits
Seguir https://github.com/iuricode/padroes-de-commits

O hook `.githooks/commit-msg` rejeita commits fora do padrão (ativar com `git config core.hooksPath .githooks`). Se um commit for rejeitado, corrija a mensagem; nunca use `--no-verify`.

Formato: `:emoji: tipo(escopo opcional): descrição` — descrição curta, em português, no imperativo.

Tipos: `feat`, `fix`, `docs`, `test`, `build`, `perf`, `style`, `refactor`, `chore`, `ci`, `raw`, `cleanup`, `remove`, `init`, `revert`, `security`. Use `!` para breaking change (`feat(api)!: ...`).

Emojis mais usados:
| Emoji | Tipo | Uso |
|---|---|---|
| :tada: 🎉 | init | commit inicial |
| :sparkles: ✨ | feat | nova funcionalidade |
| :bug: 🐛 | fix | correção de bug |
| :books: 📚 | docs | documentação |
| :bulb: 💡 | docs | comentários |
| :test_tube: 🧪 | test | testes |
| :heavy_plus_sign: ➕ / :heavy_minus_sign: ➖ | build | adicionar / remover dependência |
| :zap: ⚡ | perf | performance |
| :recycle: ♻️ | refactor | refatoração |
| :wrench: 🔧 | chore | configuração |
| :see_no_evil: 🙈 | chore | .gitignore |
| :truck: 🚚 | chore | mover/renomear |
| :card_file_box: 🗃️ | raw | dados |
| :broom: 🧹 | cleanup | limpeza de código |
| :wastebasket: 🗑️ | remove | remover arquivo |
| :lock: 🔒 | security | segurança |

Exemplo: `:sparkles: feat(spectrum): adicionar cálculo do periodograma`

## Código
O código será apresentado e explicado ao vivo pelo grupo. Prioridade máxima: simples e legível por um estudante.
- Fazer só o que a ementa pede em cada etapa: nada de comparações, figuras ou casos extras, mesmo que didáticos.
- Python direto, de cima para baixo: sem classes, sem funções genéricas/abstratas (única exceção: `espectro_amplitude`, explicada na Etapa 1 e usada em todo o notebook), sem truques (list comprehensions aninhadas, lambdas, one-liners densos).
- Uma célula = uma ideia. Antes de cada célula de código, uma célula markdown curta explicando o que ela faz e por quê.
- Nomes de variáveis em português e descritivos (`taxa_amostragem`, `espectro`), seguindo a notação da ementa (`fs`, `N`, `T`, `df`) quando ela existir.
- Comentários curtos no "porquê", em português.
- Parâmetros que o professor pode pedir para mudar ao vivo ficam em variáveis no topo da etapa.
- Só NumPy, SciPy, Matplotlib e pandas, e só técnicas, funções e fórmulas que aparecem na ementa ou no material de apoio. Nada além disso, mesmo que seja "uma conta simples".
- No notebook, as etapas 4.1–4.9 da ementa aparecem como "Etapa 1" a "Etapa 9" (subitens a/b como "Parte A/B"), com títulos descritivos; nada de "4.x" em títulos de seção ou de gráfico.
