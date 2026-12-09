# Tasks

## 1. Etapa 3 — Espectro das manchas solares

- [x] 1.1 Markdown de abertura da Etapa 3 (a ideia em português e o que esperamos: pico perto de 1/11 ≈ 0,09 ciclo/ano); célula que remove a média e imprime o valor; markdown explicando por que a média esconderia os picos; verificar que imprime média ≈ 82,2
- [x] 1.2 Célula do espectro (rfft, rfftfreq com fs = 12, amplitude como na Etapa 1) e Figura 3 com o espectro completo (0–6 ciclos/ano, eixos com unidade, salva em `output/figura_3.png`); verificar a figura e o arquivo
- [x] 1.3 Figura 4 com a ampliação até 0,5 ciclo/ano (salva em `output/figura_4.png`); verificar que o pico perto de 0,09 ciclo/ano aparece destacado
- [x] 1.4 Célula que acha os máximos locais com um laço, ordena por amplitude e mostra a tabela dos 5 maiores (frequência, período em anos, amplitude); verificar que o primeiro pico tem período ≈ 11,1 anos e que não há pontos vizinhos repetidos
- [x] 1.5 Markdown "O que vimos" com o significado de cada pico (incertos marcados como possíveis) e a conclusão ✅ da Etapa 3; atualizar o fim da Etapa 2 se necessário; verificar com "Run All" que o notebook roda do início ao fim sem erro

## Workflow follow-up

- Revisar o notebook com o grupo antes de arquivar.
- Arquivar a mudança com `/openspec-archive-change` após a revisão.
