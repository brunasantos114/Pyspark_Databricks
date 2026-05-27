# 📊 Análise de Vendas com PySpark no Databricks

Projeto de análise de dados de vendas utilizando PySpark no ambiente Databricks. Este notebook realiza ETL (Extract, Transform, Load) e análises exploratórias sobre dados de vendas de 2019.

## 🎯 Objetivo

Analisar dados de vendas para extrair insights sobre:
- Vendas totais por mês
- Desempenho por cidade/estado
- Produtos mais vendidos
- Horários de pico de vendas

## 📁 Estrutura do Projeto

```
Pyspark_Databricks/
├── Análise com PySpark.ipynb    # Notebook principal com análises
└── README.md                     # Documentação do projeto
```

## 🛠️ Tecnologias Utilizadas

- **PySpark**: Framework de processamento distribuído de dados
- **Databricks**: Plataforma unificada de analytics
- **Unity Catalog Volumes**: Armazenamento de dados
- **Python**: Linguagem de programação

## 📋 Funcionalidades

### 1. Carregamento de Dados
- Leitura de múltiplos arquivos CSV de vendas de 2019
- Uso de `dbutils.fs` para navegação no sistema de arquivos
- Union de dataframes para consolidação dos dados

### 2. Transformação de Dados
- **Criação de colunas**: Extração de Mês, Dia e Hora da data de pedido
- **Limpeza de dados**: Remoção de registros com valores nulos
- **Renomeação de colunas**: Padronização de nomes para português
- **Cálculos**: Coluna de Total (Quantidade × Valor Unitário)
- **Parsing de endereços**: Separação de Cidade e Estado

### 3. Análises Realizadas
- ✅ Vendas totais por mês
- ✅ Vendas por cidade/estado
- ✅ Produtos mais vendidos
- ✅ Análise de horários de maior volume de vendas

## 🚀 Como Executar

1. **Pré-requisitos**:
   - Conta Databricks ativa
   - Arquivos de vendas carregados no volume: `/Volumes/vendas/default/vendas/Vendas/`

2. **Execução**:
   - Abra o notebook `Análise com PySpark.ipynb` no Databricks
   - Execute as células sequencialmente
   - O compute serverless será automaticamente selecionado

## 📊 Principais Transformações PySpark

```python
# Leitura de CSV com inferência de schema
df = spark.read.csv(path, inferSchema=True, header=True)

# Criação de colunas com substring
df = df.withColumn('Mes', substring(col('Order Date'), 1, 2))

# Agregações
df.groupBy('Mes').agg({'Total':'sum'}).orderBy(desc('sum(Total)'))

# Parsing de strings
df = df.withColumn('Cidade', split(col('Endereco'), ', ')[1])
```

## 📌 Conceitos Importantes

- **dbutils**: Databricks Utilities para manipulação de arquivos
- **inferSchema**: Detecção automática de tipos de dados
- **withColumn**: Criação ou modificação de colunas
- **union**: Concatenação vertical de DataFrames
- **groupBy + agg**: Agregações de dados

## 📝 Fonte dos Dados

Dados de vendas de 2019 armazenados no Unity Catalog Volume:
- Localização: `/Volumes/vendas/default/vendas/Vendas/`
- Formato: CSV
- Período: Janeiro a Dezembro de 2019

## 👤 Autor

**Bruna Santos**
- Email: santos.brust@gmail.com
- GitHub: [@brunasantos114](https://github.com/brunasantos114)

## 📄 Licença

Este projeto é de código aberto e está disponível para fins educacionais.

---

⭐ Se este projeto foi útil para você, considere dar uma estrela no repositório!
