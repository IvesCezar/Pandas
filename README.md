# 📊 Análise de Vendas - Lanchonete

Este projeto contém uma análise exploratória de dados (EDA) de vendas de uma lanchonete, desenvolvida em Python utilizando a biblioteca **Pandas** e **Matplotlib** em um ambiente Jupyter Notebook.

## 📋 Sobre o Projeto

O objetivo da análise é extrair métricas financeiras e comportamentais a partir do registro de vendas (`vendas.csv`), respondendo a perguntas de negócio como faturamento total, ticket médio, meios de pagamento mais utilizados e produtos mais vendidos.

## 🗂️ Estrutura dos Dados

A base de dados `vendas.csv` contém **44 registros** e **7 colunas** originais (mais 1 coluna calculada durante a análise):

* `data`: Data da venda.
* `dia_semana`: Dia da semana em que ocorreu a venda.
* `produto`: Nome do item vendido (ex: *Hot Dog, X-Burguer, Batata Frita, Refrigerante, X-Salada, Suco Natural*).
* `categoria`: Categoria do produto (ex: *Lanche, Porção*).
* `quantidade`: Quantidade de itens vendidos no pedido.
* `preco_unitario`: Valor unitário do produto.
* `pagamento`: Forma de pagamento utilizada (ex: *Pix*).
* `total` *(calculada)*: Valor total da venda (`quantidade * preco_unitario`).

## 📈 Principais Insights Obtidos

A partir dos scripts executados no notebook, foram levantados os seguintes indicadores:

* **Faturamento Total:** R$ 1.107,00
* **Total de Vendas (Pedidos):** 44
* **Ticket Médio:** R$ 25,16
* **Desempenho do Pix:** Representa **26 vendas** (mais da metade dos pedidos), totalizando **R$ 685,00** em receita.
* **Ranking de Produtos (por quantidade vendida):**
  1. 🌭 **Hot Dog:** 17 unidades
  2. 🍟 **Batata Frita:** 16 unidades
  3. 🍔 **X-Burguer:** 15 unidades
  4. 🥤 **Refrigerante:** 13 unidades
  5. 🥗 **X-Salada:** 5 unidades
  6. 🧃 **Suco Natural:** 4 unidades
* **Análise Específica:** Filtragem detalhada de lanches vendidos aos sábados e geração de gráfico de barras com o volume de vendas por produto.

## 🛠️ Tecnologias Utilizadas

* **Python 3.12**
* **Pandas** (manipulação e análise de dados)
* **Matplotlib** (visualização de dados)
* **Jupyter Notebook**

## 🚀 Como Executar o Projeto

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/seu-usuario/seu-repositorio.git](https://github.com/seu-usuario/seu-repositorio.git)
   cd seu-repositorio
