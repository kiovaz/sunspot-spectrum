# filtro-passa-baixas Specification

## Purpose

Especificar, projetar e verificar o filtro passa-baixas do tema, que suaviza a série mensal de manchas solares mantendo o ciclo de ~11 anos, em uma versão IIR e uma versão FIR.

## Requirements

### Requirement: Requisitos do filtro a partir do espectro
O notebook SHALL escrever os requisitos do filtro (tipo, frequência limite da passagem e da rejeição, variação máxima na passagem e atenuação mínima na rejeição) e justificá-los com o espectro da Etapa 3 e com o requisito mínimo da ementa.

#### Scenario: Requisitos explícitos
- **WHEN** a Parte A da Etapa 7 é lida
- **THEN** ela informa: passa-baixas, passagem até 0,2 ciclo/ano com no máximo 1 dB de variação, rejeição a partir de 0,5 ciclo/ano com no mínimo 30 dB, e explica que o ciclo (≈ 0,09) fica na passagem e os períodos menores que 2 anos ficam na rejeição

### Requirement: Projeto IIR e FIR com ordem mínima
O notebook SHALL calcular a ordem mínima e projetar um filtro IIR (Chebyshev I) e um FIR (janela de Kaiser) que atendam ao requisito, e SHALL compará-los pela ordem, pelo número de coeficientes e pelo atraso.

#### Scenario: Comparação impressa
- **WHEN** a Parte B é executada
- **THEN** o notebook mostra uma tabela com a ordem e o número de coeficientes das duas versões (no IIR, ordem + 1 coeficientes em B e em A) e o atraso do FIR em meses e em anos, e informa que o atraso do IIR varia com a frequência

### Requirement: Resposta em frequência com os limites
O notebook SHALL traçar o módulo em dB e a fase das duas versões, marcando no gráfico de módulo os limites do requisito.

#### Scenario: Limites visíveis e atendidos
- **WHEN** a Figura 7 é exibida
- **THEN** o painel de módulo mostra as linhas de −1 dB até 0,2 ciclo/ano e de −30 dB a partir de 0,5 ciclo/ano, as duas curvas passam por fora das regiões proibidas, o painel de fase mostra as duas versões, os eixos têm unidade e a figura é salva em `output/`

#### Scenario: Requisito conferido em números
- **WHEN** a verificação é executada
- **THEN** o notebook imprime, para cada versão, a pior variação na passagem e a menor atenuação na rejeição, e as duas atendem ao requisito

### Requirement: Estabilidade do IIR
O notebook SHALL mostrar os polos do filtro IIR no plano z junto com o círculo unitário e SHALL confirmar que todos estão dentro dele.

#### Scenario: Polos dentro do círculo
- **WHEN** a figura dos polos é exibida
- **THEN** no painel (c) da Figura 7 os polos aparecem marcados dentro do círculo unitário, e o notebook imprime o módulo dos polos e que todos são menores que 1
