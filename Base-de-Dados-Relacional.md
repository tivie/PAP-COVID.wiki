## Base de Dados Relacional

Uma **Base de Dados** é uma coleção organizadas e estruturadas de dados que se relacionam entre eles. Uma base de dados devidamente estruturada permite o acesso a informações precisas e atualizadas.

Uma **Base de Dados Relacional (BDR)** é um tipo de base de dados que assenta num modelo relacional, ou seja, em que todos os dados são representados por [tuplos][def_tuplos] (sequencias) agrupados em relações. Dito de outra forma, podemos pensar numa BDR como uma **colecção de tabelas**, em que cada linha é um registo e cada coluna é um campo (ou variável) desse registo, e em que uma ou mais colunas de uma tabela pode ter uma relação com outra tabela.

As BDR têm mecanismos que asseguram a integridade dos dados e essa é uma das principais vantagens em usar uma verdadeira base de dados ao invés de, por exemplo, uma folha de cálculo do Excel.

## Structured Query Language (SQL)

Structured Query Language, ou Linguagem de Consulta Estruturada ou SQL (lê-se *si-qui-ul*), é a linguagem de pesquisa declarativa padrão base de dados relacional. Por ser uma linguagem declarativa, na medida em que especifica a forma como eu quero receber o resultado e não o caminho para chegar ao mesmo, é muito fácil de usar e aprender.

## Principais vantagens de uma BDR + SQL vs folha de cálculo do Excel

* É muito mais rápida a encontrar, filtrar e manipular a informação
* Permite a complexa pesquisa e manipulação de dados (através de SQL)
* Permite que muitos utilizadores modifiquem a informação ao mesmo tempo, sem que ocorra *overwriting* acidental de dados
* Tem mecanismos que asseguram a integridade de dados. Por exemplo:
    * Permite a criação de campos índice e de campos indentificadores (vulgo IDs)
    * Impede a duplicação de dados através de campos UNQIUE
    * Impede a criação de registos orfãos
    * Permite especificar que campos (colunas) podem estar vazios ou não
    * Permite especificar qo tipo de dados de cada campo (texto, número inteiro, data, data e hora, boleano, etc...)
    *...
* entre outros

Estas vantagens podem ser melhor explicadas através de um exemplo. 

### Exemplo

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

#### Permite a complexa pesquisa e manipulação de dados (através de SQL)

Imaginemos que quero encontrar todos os utentes curados, usando o critério de ter o **último exame positivo há mais de 10 dias**.

No Excel a tarefa, apesar de pouco complexa, obrigaria à utilização de fórmulares, alteração da estrutura de dados ou à criação de uma tabela/coluna nova, para conseguir filtrar os dados. Além do mais, com um grande numero de registos, como todas as fórmulas são sempre recalculadas, a folha de cálculo rapidamente se torna muito lenta. 

Em contra-partida, em SQL, a tarefa é trivial.

```sql
SELECT
  Utentes.nome,
  Utentes.num_utente,
  MAX(Exames.data)
FROM
  Exames
LEFT JOIN Utentes ON Utentes.id = Exames.utentes_id
WHERE
  Exames.resultado = 1
GROUP BY
  Utentes.nome,
  Utentes.num_utente
HAVING
  MAX(Exames.data) < CURRENT_TIMESTAMP - 10
```

Traduzindo a query para português: 

```sql
SELECT
  Utentes.nome,
  Utentes.num_utente,
  MAX(Exames.data)
FROM
  Exames
```
Selecione as colunas `nome` e `num_utente` da tabela `Utentes` e o maior valor da coluna `data` da tabela `Exames`

```sql
LEFT JOIN Utentes ON Utentes.id = Exames.utentes_id
```
Junte os registos da tabela Utentes à Tabela Exames, associando a coluna id da tabela Utentes à coluna utentes_id da tabela Exames.

```sql
WHERE
  Exames.resultado = 1
```
Onde a coluna resultado da tabela Exames for igual a 1 (positivo)

```sql
GROUP BY
  Utentes.nome,
  Utentes.num_utente
```
Agrupando os dados pelo nome e pelo num_utente (isto é, ao calcular o `MAX(Exames.data)`, encontre o valor máximo entre todos os registos quer tiverem o mesmo nome e o mesmo numero de utente)

```sql
HAVING
  MAX(Exames.data) < CURRENT_TIMESTAMP - 10
```
E em que a data de exame seja inferior ao dia de hoje menos 10 dias.


Imaginemos agora que queria encontrar todos os utentes curados, mas desta vez usando o critério de:
 - ter, pelo menos, um exame positivo
 - ter um exame negativo após esse exame positivo

No Excel seria uma tarefa extremamente complexa, com utilização de funções de *array* e muito lenta. Em SQL, a query é um relativamente simples, muito rápida e reutilizável.

```SQL
SELECT DISTINCT
  Exames.utentes_id,
  Utentes.nome,
  Utentes.num_utente,
  MIN(Exames.data) AS data_exame_positivo,
  com_exame_neg.data AS data_exame_negativo 
FROM
  Exames
RIGHT JOIN (
  SELECT
    utentes_id,
    MAX(data) as data
  FROM
    Exames
  WHERE
    Exames.resultado = 2
  GROUP BY
    utentes_id
) AS com_exame_neg
ON Exames.utentes_id = com_exame_neg.utentes_id
LEFT JOIN Utentes
  ON Utentes.id = Exames.utentes_id
WHERE
  Exames.resultado = 1
GROUP BY
  Exames.utentes_id,
  Utentes.nome,
  Utentes.num_utente,
  com_exame_neg.data

```

#### Permite que muitos utilizadores modifiquem a informação ao mesmo tempo, sem que ocorra *overwriting* acidental de dados

Imaginemos que temos 2 utilizadores (a Alice e o BOB) que estão a inserir/editar registos ao mesmo.

**No Excel (online):**
1. A Alice e o Bob estão a fazer alterações no documento.
2. A Alice termina e guarda o documento.
3. Mas o Alice tem uma internet lenta e as suas alterações demoram a ser enviadas.
4. Se o Bob clicar em guardar antes das alterações da Alice chegarem ao servidor, as alterações do Bob podem ser anuladas pela Alice.

O Excel Online tem alguns mecanismos para evitar estas situações como estas, mas nem sempre funciona, sobretudo se o documento tiver a ser alterado por muitos utilizadores em simultâneo ou tiver muitas fórmulas.

**Numa BDR**:
1. A Alice e o Bob estão a fazer alterações na base de dados.
2. A Alice termina primeiro e guarda a alteração.
3. A Alice tem uma internet lenta e as suas alterações demoram a ser enviadas.
4. O Bob acaba as alterações e envia a informação ao servidor, que chega primeiro que a Alice.
5. As alterações da Alice têm de ficar à espera que as do Bob acabem de ser processadas.
6. Nenhuma informação é perdida (excepto se ambos estiverem a alterar exactamente o mesmo registo)

Isto porque, numa BDR, existe um mecanismo de "lock" que, enquanto um registo estiver a ser alterado (geralemnte uma linha, 
mas também pode ser feito lock de uma tabela), não pode ser acedido ou modificado por outro utilizador. 
Isto torna as alterações sequenciais (isto é, processadas uma a uma).


#### Tem mecanismos que asseguram a integridade de dados

##### Permite a criação de campos índice e de campos indentificadores (vulgo IDs)

##### Impede a duplicação de dados através de campos UNQIUE
Um mecanismo muito útil é a criação de colunas *UNIQUE*, isto é, que não podem ter valores repetidos. No nosso exemplo, a tabela Utentes tem uma coluna UNQIUE que é o num de utente. Isto significa que não é possível introduzir dois utentes com o mesmo número de utentes.

##### Permite especificar que campos (colunas) podem estar vazios ou não
Outro mecanismo útil é o bloqueio da remoção de registos que têm referencias noutras tabelas. No nosso exemplo, imaginemos que, acidentalmente ou não, eu tento apagar o utente joão da tabela Utentes. Como o joão tem referencias na tabela Exames, ou seja, tem exames associados ao id dele na tabela Exames, a BDR, por definição, vai dar erro e impedir essa deleção. 
mas é possível alterar este comportamento: posso definir que quando um utente é apagado, todos os exames desse utente são também apagados.
Qualquer que seja a estratégia que escolha, impede a criação de registos órfãos, ou seja, que haja exames que não tenham um utente associado.

##### Permite especificar que campos (colunas) podem estar vazios ou não
Torna certos campos obrigatórios. No nosso exemplo, o num_utente é obrigatório. Não é possível inserir uma pessoa sem número de utente.

##### Permite especificar o tipo de dados de cada campo
Ao obrigar os dados a ter determinado formato, impede que, por exemplo, o num de utente seja preenchido com letras. Também é possível especificar o número máximo de dígitos (para não haver números de utente com mais ou menos de 9 digitos)


[def_tuplos]: https://pt.wikipedia.org/wiki/%C3%89nuplo