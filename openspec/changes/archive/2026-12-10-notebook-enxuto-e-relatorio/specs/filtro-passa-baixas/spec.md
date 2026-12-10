# Spec Delta

## MODIFIED Requirements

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
