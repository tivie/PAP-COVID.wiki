# Introdução


# Etapa 1: Base de Dados

## Objetivo
Montar uma Base de Dados Relacional


## Conceitos base

* **Base de Dados Relacional (BDR)**: é um tipo de base de dados que assenta num modelo relacional, ou seja, em que todos os dados são representados por [tuplos][def_tuplos] (sequencias) agrupados em relações. Dito de outra forma, podemos pensar numa BDR como uma **colecção de tabelas**, em que cada linha é um registo e cada coluna é um campo (ou variável) desse registo, e em que uma ou mais colunas de uma tabela pode ter uma relação com outra tabela. As BDR têm mecanismos que asseguram a integridade dos dados e essa é uma das principais vantagens em usar uma verdadeira base de dados ao invés de, por exemplo, uma folha de cálculo do Excel. Por este tipo de base de dados usar, quase exclusivamente, a linguagem SQL para aceder e manipular os dados, **são muitas vezes chamados de Base de Dados SQL**. [Mais informações aqui](https://github.com/tivie/PAP-COVID/wiki/Base-de-Dados-Relacional)

* **SQL**: é a linguagem de pesquisa padrão da grande maioria das BDR. Por ser uma linguagem muito fácil de aprender e usar e permite fazer consultas complexas com relativa facilidade e rapidez. [Mais informações aqui](https://github.com/tivie/PAP-COVID/wiki/Base-de-Dados-Relacional)

* **Servidor**: é um equipamento (hardware) dedicado a executar aplicações e serviços dentro de uma rede. É capaz de executar um conjunto específico de programas ou protocolos para fornecer serviços para outras máquinas (clientes) dentro da rede. Por vezes, o termo Servidor também é usado para designar o software que serve um determinado serviço. Exemplo: **Um Servidor SQL pode designar o software que corre uma ou mais base de dados SQL ou a máquina (hardware) onde esse software foi instalado.**

* **AZURE**: é uma plataforma destinada à execução de aplicativos e serviços, baseada nos conceitos da computação em nuvem (*cloud*). À data da elaboração deste documento, a AZURE estava a [**oferecer 12 meses gratuitos de serviços**][azure_site], nomeadamente de Servidor SQL e Base de Dados SQL.

## Pre-requesitos

1. Ter uma conta Microsoft. Pode ser usada a conta institucional ou uma conta pessoal. (NOTA: Só foi testado com a conta institucional, mas uma conta pessoal deve funcionar na mesma)
2. Instalar a aplicação [Microsoft SQL Server Management Studio (SSMS)][SSMS]


## Instruções passo a passo

### Conta no AZURE

1. Aceder a este [link][azure_site] e clicar no botão verde "Iniciar gratuitamente"

2. Preencher o formulário com dados reais (o telefone tem de ser um número onde possam receber SMS)

    ![ss1](https://raw.githubusercontent.com/tivie/PAP-COVID/main/.github/wiki-ss1.png)

3. Quando pedir a verificação por cartão de crédito, crie um mbway com 1 euro e preencha com os dados desse cartão

4. Aceite o contrato e a sua conta está criada.


### Servidor e Base de Dados SQL

1. No Portal (Quickstart Center), clique em "Set up a database"

    ![ss2](https://raw.githubusercontent.com/tivie/PAP-COVID/main/.github/wiki-ss2.png)

2. Clique no botão "Create" no quadrado referente a "Build transactional apps with with Azure SQL Database"

    ![ss3](https://raw.githubusercontent.com/tivie/PAP-COVID/main/.github/wiki-ss3.png)

3. Preencha o formulário de criação de base de dados da seguinte forma:

    1. Resource group: clique em "Create new" e escolha o nome que quiser dar. Seleccione o nome que acabou de escrever.
    2. Database name: dê um nome descritivo à base de dados (só caracteres alfabéticos, sem espaços, é recomendado)
    3. Server: Clique em "create new" e preencha o mini-formulário que lhe aparecer à direita
        1. Server name: composto por caracteres alfabéticos e traços `-`. Vai fazer parte do endereço do seu servidor, por isso, escolha um que faça sentido. Ex: aces-pl
        2. Server admin login: o username que vai ser usado para aceder à BD
        3. Password: a password que vai ser usada para aceder à base de dados. Guardar num sitio seguro pois é muito difícil recuperar
        4. Location: Escolher, se possível West Europe
        5. Clicar em OK

        ![ss4](https://raw.githubusercontent.com/tivie/PAP-COVID/main/.github/wiki-ss4.png)

    4. Clicar em Review + Create e depois em Create

4. Aguardar que a base de dados seja criada e apareça a mensagem *"Your deployment is complete"*

5. Clicar em "Access resource". No ecrã seguinte, copiar o endereço do servidor e guardar num sítio à mão, vai ser preciso depois

    ![ss5](https://raw.githubusercontent.com/tivie/PAP-COVID/main/.github/wiki-ss5.png)


### Implementação do Esquema (tabelas)

1. Fazer o download destes dois ficheiros e guarda-los numa pasta no PC:
    * [db_schema.sql][schema1]
    * [db_schema_pre_populate.sql][schema2]

1. Abrir a aplicação SSMS. Se não fez o download, pode faze-lo agora [por aqui][SSMS].

2. No ecrã de login, preencher com as informações que foram utilizadas na criação do servidor SQL
    * Server type: Database Engine
    * Server name: O endereço do servidor (ex: `o-meu-servidor.database.windows.net`) que guardámos no capitulo anterior
    * Authentication: Seleccionar "SQL Server Authentication"
    * Login: O username que escolhemos durante a criação do Servidor SQL
    * Password: A password que escolhemos durante a criação do Servidor SQL

    ![ss6](https://raw.githubusercontent.com/tivie/PAP-COVID/main/.github/wiki-ss6.png)

3. Abrir o ficheiro `db_schema.sql` no SQL Server Management Studio (SSMS)
    1. Ir ao menu File > Open > File (ou, em alternativa, pressionar `CTRL + O`)
    2. Escolher o ficheiro `db_schema.sql` na pasta onde foi guardado
    3. Se aparecer um diálogo "Inconsistent Line Endings" escolher Unix (LF) no dropdown e clicar ok
    4. Assegurar que, na barra de tarefas, no dropdown mesmo antes do comando "Executar" aparece o nome da base de dados e não master
        
        ![ss7](https://raw.githubusercontent.com/tivie/PAP-COVID/main/.github/wiki-ss7.png)

    5. Se aparecer master, mudar para o nome da base de dados
    6. Clicar em `execute`
    7. Podem aparecer alguns erros a vermelho, é normal. Podem ignorar.

4. **Repetir os passos anteriores para o ficheiro `db_schema_pre_populate.sql`**

5. Criar um utlizador

    Executar a seguinte query, alterando as informações com os dados apropriados
        
    ```sql
    INSERT INTO profissionais VALUES
    ('João das Couves', 'jdcouves@arscentro.min-saude.pt', null, '001122@arscentro.min-saude.pt', 0);
    ```

    NOTA: o segundo email 001122@arscentro.min-saude.pt corresponde ao username da conta profissional
    (o que utilizam quando fazem login no Outlook). A ARS Centro utiliza o número mecanográfico para 
    gerar os usernames, mas outras ARS usam sistemas diferentes. Para confirmarem qual é o vosso username
    no Outlook Online cliquem na vossa foto no canto superior direito e apontem o email que lá aparece.

    ![ss8](https://raw.githubusercontent.com/tivie/PAP-COVID/main/.github/wiki-ss8.png)

6. Criar uma autoridade de saúde

    Executar a seguinte query, alterando as informações com os dados apropriados
        
    ```sql
    INSERT INTO autoridade_saude VALUES
    ('João dos Nabos', null);
    ```

6. O esquema da base de dados está instalado


### Teste

Para testar que o esquema da base de dados foi correctamente aplicado, podem-se correr as seguintes queries:

#### Query

```sql
SELECT * FROM utentes;
```

#### Output

Deve aparecer uma tabela vazia.

![ss9](https://raw.githubusercontent.com/tivie/PAP-COVID/main/.github/wiki-ss9.png)


#### Query

```sql
SELECT * FROM tipos_de_contacto;
```

#### Output

![ss10](https://raw.githubusercontent.com/tivie/PAP-COVID/main/.github/wiki-ss10.png)

#### Query

```sql
SELECT * FROM profissionais;
```

#### Output

![ss11](https://raw.githubusercontent.com/tivie/PAP-COVID/main/.github/wiki-ss11.png)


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







[def_tuplos]: https://pt.wikipedia.org/wiki/%C3%89nuplo
[azure_site]: https://azure.microsoft.com/pt-pt/free/search/
[SSMS]: https://aka.ms/ssmsfullsetup
[schema1]: https://raw.githubusercontent.com/tivie/PAP-COVID/main/database/db_schema.sql
[schema2]: https://raw.githubusercontent.com/tivie/PAP-COVID/main/database/db_schema_pre_populate.sql