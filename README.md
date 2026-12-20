# MVP — Análise Exploratória e Pré-processamento de Dados

## Informações do projeto

**Título:** Análise Exploratória e Pré-processamento de Dados de Vendas no Comércio Eletrônico

**Autor:** Matheus Nascimento

**Matrícula:** 4052026000403

**Versão:** 1.0 — 20/12/2026

**Google Colab:** https://colab.research.google.com/drive/19UdSnijEQ3Ubrh5pX7GgMherofLIc5ab?usp=sharing

**Repositório GitHub:** https://github.com/vmatheus403/mvp-analise-dados-online-retail

## 1. Sobre o projeto

Este projeto foi desenvolvido como um MVP da disciplina
Análise de Dados e Boas Práticas.

O objetivo é realizar uma análise exploratória e preparar
dados transacionais de comércio eletrônico para apoiar
análises comerciais.

O trabalho contempla:

- Investigação da qualidade dos dados.
- Estatísticas descritivas.
- Visualizações e análise de distribuições.
- Identificação de cancelamentos e movimentações administrativas.
- Comparação de alternativas de pré-processamento.
- Documentação das decisões D1, D2 e D3.
- Validação dos dados preparados.

O projeto possui caráter descritivo e não contempla
treinamento de modelos de aprendizado de máquina.

## 2. Dataset

**Nome:** Online Retail

**Fonte:** UCI Machine Learning Repository

**Período:** 01/12/2010 a 09/12/2011

**Registros originais:** 541.909

**Variáveis originais:** 8

**Fonte oficial:**
https://archive.ics.uci.edu/dataset/352/online+retail

**DOI:**
https://doi.org/10.24432/C5BW33

**Arquivo utilizado:**
`online_retail.csv.gz`

O dataset foi disponibilizado no repositório em formato
CSV compactado com gzip.

O carregamento é realizado diretamente pelo GitHub,
sem necessidade de credenciais ou arquivos locais.

## 3. Perguntas investigadas

**H1:** Como o valor das vendas varia ao longo dos meses?

**H2:** Como o valor das vendas está distribuído entre os países?

**H3:** Qual é o impacto dos cancelamentos e registros inconsistentes?

## 4. Tecnologias utilizadas

O projeto utiliza:

- Python 3.13.18
- Pandas 2.2.3
- NumPy 2.4.6
- Matplotlib 3.10.0
- Seaborn 0.13.2
- Google Colab

As versões das bibliotecas também são registradas
durante a execução do notebook.

## 5. Estrutura do repositório

- `MVP_Analise_Dados_Online_Retail.ipynb`: notebook principal.
- `online_retail.csv.gz`: dataset original compactado.
- `README.md`: documentação do projeto.

## 6. Como executar

1. Acesse o notebook pelo link do Google Colab.
2. Abra o ambiente de execução.
3. Selecione a opção para reiniciar a sessão e executar tudo.
4. Aguarde a execução das células.
5. O dataset será carregado automaticamente do GitHub.
6. As tabelas, estatísticas e visualizações serão geradas.

Não é necessário baixar o dataset manualmente.

O notebook foi desenvolvido para executar as células
sequencialmente, utilizando os dados disponíveis
no repositório público.

## 7. Análise exploratória

A análise contempla:

- Dimensões e tipos das variáveis.
- Valores ausentes.
- Registros duplicados.
- Quantidades e preços não positivos.
- Cancelamentos.
- Valores extremos.
- Estatísticas descritivas.
- Distribuição geográfica.
- Evolução mensal das operações.

## 8. Pré-processamento e decisões

Foram documentadas três decisões principais.

### D1 — Tratamento de cancelamentos e movimentações administrativas

Foi selecionada uma versão analítica contendo
operações positivas, com exclusão de cancelamentos
identificados e códigos administrativos selecionados.

### D2 — Tratamento de registros duplicados

Os registros duplicados foram preservados na versão
principal devido à ausência de evidências suficientes
para classificá-los como erros.

### D3 — Avaliação dos valores extremos

Os valores extremos foram preservados após comparação
com uma alternativa baseada na exclusão pelo método IQR.

A remoção automática dos extremos provocaria uma
redução expressiva no valor total analisado.

## 9. Resultado da preparação

A versão principal preparada contém:

- **527.793 registros.**
- **11 variáveis na validação final.**
- **Valor total de operações positivas selecionadas:
  £10.272.121,42.**

Esse valor não representa o faturamento líquido da empresa,
pois cancelamentos e determinadas movimentações
administrativas foram excluídos.

## 10. Limitações

As principais limitações são:

- Dados referentes a uma única empresa.
- Período histórico limitado.
- Dezembro de 2011 incompleto.
- Ausências na identificação de clientes.
- Classificação de movimentações baseada nas informações disponíveis.
- Possibilidade de duplicidades legítimas.
- Influência de valores extremos nos indicadores.

## 11. Referências

CHEN, Daqing. Online Retail.
UCI Machine Learning Repository, 2015.

https://doi.org/10.24432/C5BW33

Documentação das bibliotecas:

- https://pandas.pydata.org/docs/
- https://numpy.org/doc/
- https://matplotlib.org/stable/
- https://seaborn.pydata.org/

## 12. Autor

**Matheus Nascimento**

MVP — Análise de Dados e Boas Práticas.
