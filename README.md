# Análise de Dados do Censo dos EUA com PySpark

Este projeto realiza uma análise exploratória, agrupamento (clustering) e classificação de dados do censo dos EUA utilizando PySpark. O objetivo é identificar padrões nos dados e prever a renda dos indivíduos com base em suas características demográficas e socioeconômicas.

## 📌 Visão Geral

O projeto consiste nas seguintes etapas:
1. **Análise Exploratória de Dados (EDA)**: Verificação de valores ausentes, análise de variáveis categóricas e numéricas.
2. **Pré-processamento**: Tratamento de valores ausentes, indexação e codificação de variáveis categóricas.
3. **Agrupamento (Clustering)**: Aplicação do algoritmo KMeans para identificar clusters naturais nos dados, com seleção do número ideal de clusters usando o Método do Cotovelo.
4. **Classificação**: Treinamento de um modelo de Regressão Logística com validação cruzada para prever a renda dos indivíduos (">50K" ou "<=50K").
5. **Visualização**: Redução de dimensionalidade com PCA para visualização dos clusters em 2D.

## 📊 Dicionário de Dados

O conjunto de dados contém as seguintes colunas:
- `age`: Idade da pessoa.
- `workclass`: Tipo de empregador (ex: "Private", "Self-emp-not-inc").
- `fnlwgt`: Peso final dos indivíduos (usado para ponderação).
- `education`: Nível de educação mais alto alcançado.
- `education-num`: Número de anos de educação formal.
- `marital-status`: Estado civil.
- `occupation`: Tipo de ocupação.
- `relationship`: Relação com o chefe da família.
- `race`: Raça do indivíduo.
- `sex`: Sexo ("Male" ou "Female").
- `capital-gain`: Ganhos de capital.
- `capital-loss`: Perdas de capital.
- `hours-per-week`: Horas trabalhadas por semana.
- `native-country`: País de origem.
- `income`: Rótulo alvo (">50K" ou "<=50K").

## 🛠️ Pré-requisitos

- Python 3.x
- PySpark
- Bibliotecas: `matplotlib`, `pandas`

## 🚀 Como Executar

1. **Preparação do Ambiente**:
   - Certifique-se de ter o PySpark instalado. Caso contrário, instale com:
     ```bash
     pip install pyspark
     ```
   - Instale as dependências adicionais:
     ```bash
     pip install matplotlib pandas
     ```

2. **Execução do Script**:
   - Coloque o arquivo de dados `adult-preprocessed.data` no mesmo diretório do script.
   - Execute o script Python:
     ```bash
     python censo_usa_spark.py
     ```

## 📌 Resultados

- **Método do Cotovelo**: O gráfico gerado ajuda a identificar o número ideal de clusters (k) para o KMeans.
- **Visualização dos Clusters**: Gráficos PCA mostram a distribuição dos clusters nos dados de treino e teste.
- **Classificação**: A acurácia do modelo de Regressão Logística é exibida, juntamente com os melhores hiperparâmetros encontrados.

## 📂 Estrutura do Projeto

- `censo_usa_spark.py`: Script principal contendo toda a lógica de análise, clustering e classificação.
- `adult-preprocessed.data`: Arquivo de dados do censo (não incluído neste repositório; deve ser obtido separadamente).

## 📄 Observações

- Certifique-se de que o arquivo de dados está no formato correto e possui todas as colunas especificadas no esquema.
- O script foi originalmente desenvolvido no Google Colab, mas pode ser adaptado para execução local.

## 📧 Contato

Para dúvidas ou sugestões, entre em contato com o autor do projeto.