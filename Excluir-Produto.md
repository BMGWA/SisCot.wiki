##Especificação de Caso de Uso: Excluir Produto

###Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 10/09/2015 | 0.1 | Elaboração Inicial | Iago Rodrigues |
| 10/09/2015 | 1.1 | Detalhamento da Especificação | Iago Rodrigues |

***

### 1. Descrição

Este caso de uso permite ao usuário que exclua um produto já cadastrado.

### 2. Ator
Gerente

***

### 3. Pré-condições
O usuário deverá estar logado na aplicação com uma conta do tipo "Gerente" para poder ter usar essa funcionalidade.

***

### 4. Pós-condições
O produto selecionado estará apagado dos registros do sistema.

***

### 5. Fluxo de Eventos

#### 5.1 Fluxo Principal
>P1: O usuário seleciona a opção de excluir produto.<br>
>P2: O sistema mostra uma lista com todos os produtos registrados.<br>
>P3: O usuário seleciona o produto que deseja excluir.<br>
>P4: O sistema pede uma confirmação do usuário para exclusão do produto.<br>
>P5: Caso o usuário confirme a exclusão, o sistema efetiva a exclusão dos registro do produto.<br>

#### 5.2 Fluxo Alternativo

##### A1. Usuário cancela a exclusão
>A1.1: No passo P5 do fluxo principal, se o usuário não confirmar a exclusão do produto selecionado o sistema volta para a lista de produtos.

#### 5.3 Fluxo de Exceção
Não se aplica.

***

