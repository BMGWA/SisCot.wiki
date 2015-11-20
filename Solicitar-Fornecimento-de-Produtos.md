##Especificação de Caso de Uso: Solicitar Fornecimento de Produtos

###Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 10/09/2015 | 1.0 | Elaboração Inicial | Iago Rodrigues |
| 20/11/2015 | 2.0 | Detalhamento do Caso de Uso | Tiago Assunção |

***

### 1. Descrição

Este caso de uso permite ao gerente que ele crie uma solicitação de fornecimento de produtos, utilizando os produtos já cadastrados no sistema para preencher a solicitação. Essa lista de produtos então estará disponível para os fornecedores poderem acessar e dar o seu valor de vendas pelos produtos de seus interesses em vender.

### 2. Ator
Gerente

***

### 3. Pré-condições
Possuir Produtos cadastrados na base de dados.
***

### 4. Pós-condições
Uma cotação criada com os produtos solicitados
***

### 5. Fluxo de Eventos

#### 5.1 Fluxo Principal
1. O gerente solicita o fornecimento de Produtos.
2. O gerente seleciona quais produtos cadastrados na base de dados ele deseja solicitar.
3. O gerente confirma a solicitação de produtos.

#### 5.2 Fluxo Alternativo
2. a. 1. O gerente não seleciona nenhum produto.
2. a. 2. O gerente confirma a solicitação de produtos. 
2. a. 3. O sistema retorna que não é possível cadastrar um fornecimento com essa quantidade de produtos.

#### 5.3 Fluxo de Exceção

***

### 6. Regras de Negócio
1. Não devem ser cadastrados fornecimentos de produto sem nenhum produto