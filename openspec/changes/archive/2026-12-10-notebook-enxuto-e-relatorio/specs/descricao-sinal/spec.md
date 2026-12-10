# Spec Delta

## ADDED Requirements

### Requirement: Descrição das colunas
O notebook SHALL descrever, antes da carga, as colunas do CSV, indicando as duas que entram na análise (`data` como tempo e `manchas` como sinal) e o que as demais trazem.

#### Scenario: Colunas explicadas
- **WHEN** a abertura da Etapa 2 é lida
- **THEN** o texto informa que o CSV não tem cabeçalho e usa `;`, que das sete colunas são usadas `data` e `manchas`, e que valores ausentes valem −1; os nomes usados na carga do CSV são os mesmos do dicionário em `docs/PROJECT.md`

## MODIFIED Requirements

### Requirement: Carga da série mensal
O notebook SHALL carregar `data/sunspots_monthly.csv` e usar como sinal a coluna da média mensal de manchas, com o tempo dado pela coluna de data fracionária, em anos.

#### Scenario: Série carregada
- **WHEN** a célula de carga é executada
- **THEN** o notebook imprime o número de meses lidos e quantos meses são provisórios

#### Scenario: Dados ausentes
- **WHEN** a série é carregada
- **THEN** o notebook informa quantos valores ausentes (-1) existem na coluna do sinal

## REMOVED Requirements

### Requirement: Dicionário de colunas
**Reason**: O notebook revisado descreve as colunas em texto, sem tabela.
**Migration**: Substituído por "Descrição das colunas"; o dicionário completo fica em `docs/PROJECT.md`.

