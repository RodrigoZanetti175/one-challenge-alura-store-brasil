# Challenge Alura Store Brasil

## Objetivo do projeto

Este projeto tem como objetivo analisar o desempenho de quatro lojas da rede **Alura Store Brasil** a partir de dados de vendas, apoiando uma decisão estratégica sobre **qual loja deve ser vendida**.

A análise foi construída em um notebook Jupyter e considera indicadores de negócio para comparar as unidades e justificar a decisão final com base em dados.

## Análises realizadas

No notebook são realizadas as seguintes etapas:

1. **Importação dos dados** das quatro lojas (arquivos CSV hospedados no GitHub)
2. **Análise de faturamento** por loja
3. **Análise de vendas por categoria** de produto
4. **Média de avaliação** das lojas
5. **Produtos mais e menos vendidos** por unidade
6. **Visualizações gráficas** para comparação dos indicadores
7. **Relatório final** com a decisão estratégica

## Decisão do relatório

Com base nos indicadores analisados, a conclusão do notebook recomenda a **venda da Loja 4**, principalmente pelo menor faturamento relativo, mantendo avaliação de clientes em patamar satisfatório.

## Dependências utilizadas

As principais bibliotecas usadas no projeto são:

- `pandas`
- `matplotlib`
- `jupyter` / `notebook` (para executar o arquivo `.ipynb`)

## Requisitos

- Python 3.10+ (recomendado)
- Acesso à internet (os dados são carregados via URL)

## Como executar

1. Clone ou baixe este repositório
2. Instale as dependências:

```bash
pip install pandas matplotlib notebook
```

3. Inicie o Jupyter Notebook:

```bash
jupyter notebook
```

4. Abra o arquivo `AluraStoreBrasil.ipynb`
5. Execute as células em ordem para reproduzir toda a análise

## Estrutura do projeto

- `AluraStoreBrasil.ipynb`: notebook principal com toda a análise
- `README.md`: documentação do projeto

## Observações

- Os dados são obtidos de fontes públicas da Alura via links diretos no notebook.
- Os resultados podem variar caso os dados de origem sejam alterados.

