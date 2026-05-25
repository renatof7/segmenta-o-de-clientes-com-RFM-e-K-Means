# Segmentação de Clientes com RFM e K-Means

Projeto de análise e segmentação de clientes utilizando a metodologia **RFM (Recency, Frequency, Monetary)** combinada com o algoritmo **K-Means**. O objetivo é identificar grupos de clientes com comportamentos de compra semelhantes para apoiar estratégias de marketing, retenção e relacionamento.

<div align="center">
  <img src="./assets/Clustering.png" alt="Dashboard principal com visão consolidada dos projetos" width="900" />
</div>

## Sobre o projeto

Este projeto parte de uma base transacional de vendas contendo informações de pedidos, produtos, quantidade, preço unitário, clientes e país. A partir desses dados, foi realizado o tratamento da base e a construção de variáveis para análise de comportamento de compra.

Em seguida, foi aplicada a técnica de clusterização para agrupar clientes com padrões semelhantes, permitindo gerar segmentos mais úteis para ações orientadas por dados.

## Objetivo

O principal objetivo deste projeto é transformar dados de transações em inteligência de negócio por meio da segmentação de clientes.

Com isso, é possível:

- identificar clientes mais valiosos;
- reconhecer clientes com baixa recorrência;
- apoiar campanhas de retenção;
- personalizar ofertas e estratégias de marketing;
- melhorar a compreensão do comportamento de compra.

## Dados utilizados

A base contém variáveis como:

- `InvoiceNo`: identificador da fatura
- `StockCode`: código do produto
- `Description`: descrição do produto
- `Quantity`: quantidade comprada
- `InvoiceDate`: data e hora da transação
- `UnitPrice`: preço unitário
- `CustomerID`: identificador do cliente
- `Country`: país
- `TotalSum`: valor total da compra, calculado como quantidade × preço unitário

## Etapas do projeto

O notebook contempla as seguintes etapas:

1. Leitura da base de dados com Pandas.
2. Remoção de registros sem `CustomerID`.
3. Conversão do identificador do cliente para string.
4. Tratamento da coluna de data.
5. Criação da variável `TotalSum`.
6. Filtragem de registros com quantidade e preço positivos.
7. Construção da base RFM.
8. Transformação logarítmica para reduzir assimetria.
9. Padronização com `StandardScaler`.
10. Definição do número ideal de clusters com o método do cotovelo.
11. Aplicação do algoritmo `K-Means`.
12. Criação da coluna `Cluster` para segmentação final.

## Técnicas utilizadas

- Análise exploratória de dados
- Engenharia de atributos
- RFM Analysis
- Normalização logarítmica
- Padronização de variáveis
- Método do cotovelo
- Clusterização com K-Means

## Tecnologias e bibliotecas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## Estrutura do projeto

```bash
segmentacao-clientes-rfm/
├─ rid-157020-3.ipynb
├─ data.csv
├─ assets/
│  └─ clustering.jpg
└─ README.md
```

## Aplicações de negócio

Esse tipo de segmentação pode ser usado para:

- campanhas direcionadas por perfil de cliente;
- identificação de clientes de alto valor;
- estratégias de fidelização;
- recuperação de clientes inativos;
- priorização comercial com base em comportamento.

## Próximos passos

- interpretar os clusters com mais profundidade;
- nomear os grupos com perfis de negócio;
- criar visualizações comparando os clusters;
- testar métricas adicionais de avaliação;
- comparar o resultado com outros algoritmos de clusterização.

## Notebook

O projeto foi desenvolvido em notebook Python, com foco em análise, tratamento de dados e aplicação prática de técnicas de machine learning não supervisionado.

## Imagem do projeto

![Clusterização de clientes com RFM e K-Means](./assets/clustering.jpg)

## Autor

Projeto desenvolvido para fins de estudo e portfólio na área de dados, machine learning e analytics.
