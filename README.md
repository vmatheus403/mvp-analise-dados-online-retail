# MVP — Análise Exploratória e Pré-processamento de Dados

## Sobre o projeto

Este projeto foi desenvolvido como um MVP de Análise
de Dados e Boas Práticas.

O objetivo é realizar uma análise exploratória e
preparar dados transacionais de comércio eletrônico
para apoiar análises comerciais.

O trabalho contempla investigação da qualidade dos
dados, estatísticas descritivas, visualizações,
comparação de alternativas e decisões de
pré-processamento.

Não são treinados modelos de aprendizado de máquina.

## Dataset

**Nome:** Online Retail

**Fonte:** UCI Machine Learning Repository

**Período:** 01/12/2010 a 09/12/2011

**Registros originais:** 541.909

**Variáveis originais:** 8

Fonte oficial:
https://archive.ics.uci.edu/dataset/352/online+retail

## Perguntas investigadas

- H1: Como o valor das vendas varia ao longo dos meses?
- H2: Como o valor das vendas está distribuído entre os países?
- H3: Qual é o impacto dos cancelamentos e registros inconsistentes?

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

As versões utilizadas estão registradas no notebook.

## Estrutura do repositório

- `Template_MVP_Revisado.ipynb`: notebook principal.
- `online_retail.csv.gz`: dataset original em CSV compactado.
- `README.md`: documentação do projeto.

## Como executar

1. Abra o notebook `Template_MVP_Revisado.ipynb` no Google Colab.
2. Execute as células na ordem apresentada.
3. O dataset será carregado automaticamente do GitHub.
4. Não é necessário baixar arquivos manualmente.
5. As análises, tabelas e visualizações serão geradas durante a execução.

## Pré-processamento

Foram documentadas três decisões principais:

**D1:** Seleção das operações positivas de mercadorias,
considerando cancelamentos e códigos administrativos.

**D2:** Manutenção de registros duplicados, diante da
ausência de evidências suficientes para removê-los.

**D3:** Manutenção de valores extremos, após comparação
do impacto de sua exclusão pelo método IQR.

## Resultado da preparação

A versão principal preparada contém:

- 527.793 registros.
- 11 variáveis na validação final.
- Valor total de operações positivas selecionadas:
  £10.272.121,42.

Esse valor não representa o faturamento líquido da empresa.

## Limitações

- Dados referentes a uma única empresa.
- Período histórico limitado.
- Dezembro de 2011 incompleto.
- Ausências na identificação de clientes.
- Classificação de movimentações baseada nas informações disponíveis.

## Autor

Matheus Nascimento

## Referência

CHEN, Daqing. Online Retail.
UCI Machine Learning Repository, 2015.

https://doi.org/10.24432/C5BW33
