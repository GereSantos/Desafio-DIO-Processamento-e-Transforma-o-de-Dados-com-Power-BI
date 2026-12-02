# Azure Company --- Análise de Dados com Power BI

Este projeto foi desenvolvido como parte de um desafio da **DIO**, com o
objetivo de praticar o processo de preparação, modelagem e análise de
dados utilizando o Power BI.

A ideia foi trabalhar com uma base de dados de uma empresa fictícia,
organizar as informações e transformar os dados em um painel simples,
que ajude a visualizar alguns indicadores importantes da operação.

## Objetivo do desafio

Conectar uma base de dados ao Power BI, realizar os ajustes necessários,
estruturar os relacionamentos entre as tabelas e construir um relatório
com indicadores e análises sobre funcionários, departamentos e projetos.

## Ferramentas utilizadas

-   **MySQL:** criação e armazenamento do banco de dados.
-   **Power BI Desktop:** conexão com a base, modelagem e criação do
    relatório.
-   **Power Query:** limpeza, transformação e preparação dos dados.
-   **DIO:** plataforma onde o desafio foi proposto.

## Banco de dados

Foi criado o banco `azure_company`, utilizando MySQL. A estrutura contém
as seguintes tabelas:

-   `employee` --- informações dos funcionários.
-   `departament` --- informações dos departamentos.
-   `dept_locations` --- locais associados aos departamentos.
-   `project` --- projetos da empresa.
-   `works_on` --- relação entre funcionários e projetos, incluindo as
    horas trabalhadas.
-   `dependent` --- informações dos dependentes dos funcionários.

## O que foi desenvolvido

### 1. Preparação e transformação dos dados

No Power Query, foram realizadas etapas para deixar os dados prontos
para análise, como:

-   Revisão e ajuste dos tipos de dados.
-   Tratamento das informações sem valor, preservando os campos nulos
    quando faziam sentido.
-   Junção da tabela de funcionários com a tabela de departamentos para
    trazer o nome do departamento.
-   Junção da tabela de funcionários com ela mesma para identificar os
    respectivos gerentes.
-   Criação de nomes completos para funcionários e gerentes.
-   Separação do endereço em colunas distintas.
-   Agrupamento de dados para análise da quantidade de funcionários por
    gerente.

Também foi mantida uma consulta auxiliar com as localidades dos
departamentos, sem carregá-la para o modelo principal, evitando
duplicações na dimensão de departamentos.

### 2. Modelagem dos dados

Foram configurados relacionamentos entre as tabelas para permitir que os
dados fossem analisados em conjunto:

-   Funcionários e departamentos.
-   Funcionários e dependentes.
-   Funcionários e projetos, por meio da tabela `works_on`.
-   Projetos e horas trabalhadas.

A modelagem foi validada no Power BI antes da construção dos visuais.

### 3. Relatório no Power BI

Foi montado um painel com quatro indicadores principais:

  Indicador                      Resultado
  ---------------------------- -----------
  Total de funcionários                  8
  Total de departamentos                 3
  Total de projetos                      6
  Total de horas trabalhadas           275

Além dos indicadores, o relatório apresenta três análises:

-   **Funcionários por departamento:** mostra a quantidade de
    funcionários em cada departamento.
-   **Horas trabalhadas por projeto:** apresenta o total de horas
    registradas em cada projeto.
-   **Funcionários por gerente:** apresenta os gerentes e a quantidade
    de funcionários associados a cada um.

Para a última análise, foi utilizada uma tabela em vez de um gráfico. A
escolha deixou a leitura mais direta e facilitou a comparação entre os
gerentes.

## Resultado

Ao final, foi construído um painel com uma visão geral dos funcionários,
departamentos e projetos da Azure Company.

Mais do que montar os gráficos, o desafio foi uma oportunidade de
praticar o fluxo de trabalho de análise de dados: criar e consultar a
base, preparar os dados, entender os relacionamentos e apresentar as
informações de uma forma clara.

## Aprendizados

Durante o desenvolvimento, pratiquei principalmente:

-   Conexão entre MySQL e Power BI.
-   Transformação de dados com Power Query.
-   Relacionamentos e modelagem de dados.
-   Contagem distinta e agregação de informações.
-   Construção de indicadores e visuais.
-   Organização de um relatório para facilitar a leitura.

------------------------------------------------------------------------

**Projeto desenvolvido para fins de estudo, como parte de um desafio da
DIO.**

<img width="1387" height="788" alt="Dashboard" src="https://github.com/user-attachments/assets/f675eba6-d3b2-4177-8a0b-db1aeb663b3e" />
