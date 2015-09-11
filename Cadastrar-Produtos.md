##Especificação de Caso de Uso: Cadastrar Produto

###Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 10/09/2015 | 1.0 | Elaboração Inicial | Iago Rodrigues |
| 10/09/2015 | 1.1 | Detalhamento da especificação | Iago Rodrigues |

***

### 1. Descrição

Este caso de uso permite ao usuário que cadastre um produto dentro do sistema, com seus respectivos atributos.

***

### 2. Ator
Gerente

***

### 3. Pré-condições
O gerente deve estar logado na aplicação para poder ter os privilégios de conta de gerente para poder usar essa funcionalidade

***

### 4. Pós-condições
O Produto cadastrado deve estar registrado no sistema e acessível para os usuários, de acordo com seus privilégios de conta.

***

### 5. Fluxo de Eventos

#### 5.1 Fluxo Principal
>P1: O ator escolhe a opção de cadastrar produto.<br>
>P2: O sistema mostra uma página com os dados que devem ser preenchidos pelo ator para cadastrar o produto: Nome, Descrição e Categoria.<br>
>P3: O usuário preenche todos os dados corretamente e confirma o cadastro.<br>
>P4: O sistema faz uma validação dos dados. Se estiverem corretos, o sistema salva o produto cadastrado no banco de dados.<br>

#### 5.2 Fluxo Alternativo

##### A1. Usuário deixou um dos atributos vazio
>A1.1: No passo P4 do fluxo principal, se o sistema perceber que um dos campos está vazio, ele mostra uma mensagem informando ao usuário que existe um campo vazio e que ele precisa preencher todos para efetuar o cadastro e não efetiva o mesmo.

##### A2. Produto já existente
>A2.1: No passo P4 do fluxo principal, se o sistema perceber que o nome do produto já existe entre os produtos cadastrados, ele informa ao usuário que este produto já esta cadastrado e não registra o novo cadastro.

#### 5.3 Fluxo de Exceção

Não se aplica.

***
