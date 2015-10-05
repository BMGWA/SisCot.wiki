##Especificação de Caso de Uso: Cadastrar Cotação

###Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 05/10/2015 | 1.0 | Elaboração Inicial | Tiago Ribeiro |
| 05/10/2015 | 1.1 | Detalhamento da especificação | Tiago Ribeiro |

***

### 1. Descrição

Este caso de uso permite ao usuário que cadastre uma cotação dentro do sistema, com seus respectivos atributos.

***

### 2. Ator
Gerente

***

### 3. Pré-condições
O usuário deverá estar logado na aplicação com uma conta do tipo "Gerente" para poder usar essa funcionalidade e acionar a funcionalidade de abrir Cotação.

***

### 4. Pós-condições
A Cotação cadastrada deve estar registrada no sistema e acessível para os usuários, de acordo com seus privilégios de conta.

***

### 5. Fluxo de Eventos

#### 5.1 Fluxo Principal
>P1: O ator escolhe a opção de cadastrar Cotação.<br>
>P2: O sistema mostra uma página com os dados que devem ser preenchidos pelo ator para cadastrar o Cotação: Lista de Produtos da Cotação.<br>
>P3: O gerente escolhe os produtos que estarão na cotação e confirma o cadastro.<br>
>P4: O sistema faz uma validação dos dados. Se estiverem corretos, o sistema salva o produto cadastrado no banco de dados.<br>

#### 5.2 Fluxo Alternativo

##### A1. O Gerente não selecionou nenhum produto para a cotação
>A1.1: No passo P4 do fluxo principal, se o sistema perceber que não existem produtos, o sistema não permite que seja cadastrada a Cotação.


#### 5.3 Fluxo de Exceção

Não se aplica.

***
