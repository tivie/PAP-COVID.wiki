# Introdução


# Etapa 1: Base de Dados

## Objetivo

## Conceitos base

### Base de Dados Relacional

Uma **Base de Dados** é uma coleção organizadas e estruturadas de dados que se relacionam entre eles. Uma base de dados devidamente estruturada permite o acesso a informações precisas e atualizadas.

Uma **Base de Dados Relacional (BDR)** é um tipo de base de dados que assenta num modelo relacional, ou seja, em que todos os dados são representados por [tuplos][1] (sequencias) agrupados em relações. Dito de outra forma, podemos pensar numa BDR como uma **colecção de tabelas**, em que cada linha é um registo e cada coluna é um campo (ou variável) desse registo, e em que uma ou mais colunas de uma tabela pode ter uma relação com outra tabela.

As BDR têm mecanismos que asseguram a integridade dos dados e essa é uma das principais vantagens em usar uma verdadeira base de dados ao invés de, por exemplo, uma folha de cálculo do Excel.

### Structured Query Language (SQL)

Structured Query Language, ou Linguagem de Consulta Estruturada ou SQL (lê-se *si-qui-ul*), é a linguagem de pesquisa declarativa padrão base de dados relacional. Por ser uma linguagem declarativa, na medida em que especifica a forma como eu quero receber o resultado e não o caminho para chegar ao mesmo, é muito fácil de usar e aprender.

### Principais vantagens de uma BDR + SQL vs folha de cálculo do Excel

* É muito mais rápida a encontrar, filtrar e manipular a informação
* Permite a complexa pesquisa e manipulação de dados (através de SQL)
* Permite que muitos utilizadores modifiquem a informação ao mesmo tempo, sem que ocorra *overwriting* acidental de dados
* Tem mecanismos que asseguram a integridade de dados. Por exemplo:
    * Permite a criação de campos índice e de campos indentificadores (vulgo IDs)
    * Impede a duplicação de dados através de campos únicos
    * Impede a criação de registos orfãos
    * Permite especificar que campos (colunas) podem estar vazios ou não
    * Permite especificar que o tipo de dados de cada campo (texto, número inteiro, data, data e hora, boleano, etc...)
    *...
* entre outros

Estas vantagens podem ser melhor explicadas através de um exemplo. 


#### Exemplo

Imaginemos que eu quero criar uma base de dados com os exames dos utentes que estou a seguir. Para a minha BDR tenho os seguintes requisitos:

* Os utentes têm de ser todos identificados pelo número de utente do SNS
* Não quero duplicação de utentes
* Cada utente pode ter nenhum, um ou mais exames

Com estes requisitos em mente, elaboro o seguinte esquema:

```dbml
Table "Utentes" {
  "id" int [not null, increment, pk]
  "nome" varchar(255) [not null]
  "num_utente" bigint [not null, unique]
  "email" varchar(255) [null]
}

Table "Exames" {
  "id" int [not null, increment, pk]
  "utentes_id" int [not null, ref: > Utentes.id]
  "data" date [not null]
  "resultado" int [not null, ref: > class_resultado.id]
}

Table "class_resultado" {
  "id" int [not null, increment, pk]
  "classificacao" varchar(255) [not null]
}
```

***Tabela 1 - Utentes***

| id | nome  | num_utente | email           |
|----|-------|------------|-----------------|
| 1  | joão  | 123456789  | joao@gmail.com  |
| 2  | maria | 987654321  |                 |
| 3  | manel | 333444555  | manel@gmail.com |
| 4  | ana   | 111222333  |                 |


***Tabela 2 - Exames***

| id | utentes_id  | data_exame | resultado |
|----|-------------|------------|-----------|
| 1  | 1           | 2020-10-01 | 1         |
| 2  | 1           | 2020-10-10 | 3         |
| 3  | 1           | 2020-10-15 | 2         |
| 4  | 2           | 2020-10-20 | 2         |
| 5  | 3           | 2020-09-12 | 1         |
| 6  | 3           | 2020-09-15 | 1         |
| 7  | 3           | 2020-09-18 | 1         |
| 8  | 3           | 2020-09-21 | 1         |
| 9  | 3           | 2020-09-25 | 2         |
| 10 | 4           | 2020-11-01 | 1         |


***Tabela 3 - Class_resultado***

| id | classificacao |
|----|---------------|
| 1  | positivo      |
| 2  | negativo      |
| 3  | inconclusivo  |

##### Permite a complexa pesquisa e manipulação de dados (através de SQL)

Imaginemos que quero encontrar todos os utentes não curados, usando o critério de ter de ter um teste negativo para ser considerado curado.

posso 



Se eu tentar introduzir de novo o João, que tem o nú


## Pre-requesitos

## Instruções passo a passo

### Conta no AZURE

### Servidor e Base de Dados SQL

### Implementação do Esquema (tabelas)

### Teste


# Etapa 2: Formulários Públicos

## Objetivo

## Conceitos base

## Pre-requesitos

## Instruções passo a passo

### Conta no github

### _Fork_ do repositório

### Flows dos Formulários

### Teste 


# Etapa 3: Deploy das aplicações

## Objetivo

## Conceitos base

## Pre-requesitos

## Instruções passo a passo

### Instalação do Gestor de Equipas

### Instalação do Gestor de Casos

### Instalação do Gestor de Processo Clínico







[1]: https://pt.wikipedia.org/wiki/%C3%89nuplo