##Especificação de Caso de Uso: Excluir Produto

###Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 05/10/2015 | 1.0 | Elaboração Inicial | Tiago Ribeiro |
| 05/10/2015 | 1.1 | Detalhamento da especificação | Tiago Ribeiro |

***

### 1. Descrição

Este caso de uso permite ao usuário que exclua uma Cotação já cadastrada.

### 2. Ator
Gerente

***

### 3. Pré-condições
O usuário deverá estar logado na aplicação com uma conta do tipo "Gerente" para poder ter usar essa funcionalidade.

***

### 4. Pós-condições
A Cotação selecionada estará apagado dos registros do sistema.

***

### 5. Fluxo de Eventos

#### 5.1 Fluxo Principal
>P1: O usuário seleciona a opção de excluir Cotação.<br>
>P2: O sistema mostra uma lista com todos as Cotação registradas.<br>
>P3: O usuário seleciona a Cotação que deseja excluir.<br>
>P4: O sistema pede uma confirmação do usuário para exclusão da Cotação.<br>
>P5: Caso o usuário confirme a exclusão, o sistema efetiva a exclusão dos registro da Cotação.<br>

#### 5.2 Fluxo Alternativo

##### A1. Usuário cancela a exclusão
>A1.1: No passo P5 do fluxo principal, se o usuário não confirmar a exclusão da Cotação selecionada o sistema volta para a lista de Cotação.

#### 5.3 Fluxo de Exceção
Não se aplica.

***
