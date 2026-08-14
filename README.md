Sistema de Análise de Dados com Python

Análise exploratória de dados de cancelamento de clientes (churn), desenvolvida em Python com Pandas e Plotly.

## Objetivo do Projeto

Este projeto foi desenvolvido para analisar dados relacionados ao cancelamento de clientes, fenômeno conhecido no meio empresarial como *churn* — a taxa de clientes que deixam de utilizar um produto ou serviço em determinado período.

A partir da base de dados `cancelamentos.csv`, o objetivo foi identificar padrões de comportamento que ajudassem a compreender por que e em que momento os clientes tendem a cancelar. A proposta central do projeto foi vivenciar, na prática, todas as etapas de um processo real de análise de dados: carregar as informações, tratá-las, explorá-las e extrair conclusões visuais que possam apoiar decisões de negócio.

## Tecnologias Utilizadas

- **Python** — linguagem principal do projeto
- **Jupyter Notebook** (`pratica_aula_2.ipynb`) — ambiente de desenvolvimento que permite executar e validar o código em blocos (células)
- **Pandas** — leitura do arquivo CSV, tratamento de dados e operações de agrupamento (`groupby`) e filtragem
- **Plotly** — construção de gráficos interativos para visualização dos resultados

## Como Executar

```bash
pip install pandas plotly jupyter
jupyter notebook pratica_aula_2.ipynb
```

## O Que Foi Aprendido

O principal aprendizado obtido com este projeto foi compreender que a maior parte do esforço em uma análise de dados não está na análise propriamente dita, mas na preparação da base de dados — entender a estrutura das informações, tratar valores ausentes e organizar os dados de forma que a análise subsequente fizesse sentido.

Também foi possível compreender a utilidade prática do agrupamento de dados (`groupby`) para transformar uma base de informações brutas em respostas objetivas — por exemplo, agrupar clientes por características em comum e comparar as taxas de cancelamento entre diferentes grupos.

Outro aprendizado relevante foi sobre comunicação de dados: um gráfico bem construído comunica um padrão muito mais rápido e de forma mais acessível do que uma tabela de números, o que se mostra essencial quando a análise precisa ser compreendida por pessoas sem familiaridade com o código-fonte.

Por fim, este projeto reforçou a diferença entre executar um código que funciona e efetivamente compreender o motivo pelo qual ele funciona — cada etapa de tratamento e filtragem dos dados exigiu justificar por que aquela decisão fazia sentido diante do problema de cancelamento de clientes analisado.

---

Projeto desenvolvido como parte dos estudos práticos em Python e análise de dados.