##Especificação de Caso de Uso: Realizar Cadastro

###Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 10/09/2015 | 1.0 | Elaboração Inicial | Iago Rodrigues |

***

### 1. Descrição

Este caso de uso permite ao fornecedor que realize seu cadastro no sistema.

### 2. Ator
Fornecedor.

***

### 3. Pré-condições
Estar no sistema na tela de login.
***

### 4. Pós-condições
Autorização de login enviada para o gerente.
***

### 5. Fluxo de Eventos
#### 5.1 Fluxo Principal
1. O fornecedor seleciona a opção de se cadastrar no sistema.
2. O fornecedor preenche os dados necessários para efetuar o cadastro.
3. O sistema retorna a confirmação do cadastro.
4. O sistema informa que o cadastro foi enviado para a solicitação de autorização por parte do gerente.

#### 5.2 Fluxo Alternativo
2. a. 1. O fornecedor não informa todos os dados de maneira correta.
2. a. 2. O sistema informa que existem dados preenchidos de forma errônea. 

#### 5.3 Fluxo de Exceção

***

### 6. Regras de Negócio

O fornecedor deve ser autorizado pelo Gerente para que possa utilizar o sistema.