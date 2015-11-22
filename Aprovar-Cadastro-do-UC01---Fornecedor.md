##Especificação de Caso de Uso: Aprovar Cadastro do Fornecedor

###Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 13/09/2015 | 1.0 | Elaboração Inicial | Iago Rodrigues |
|22/09/2015 | 1.1 | Detalhamento do Caso de Uso | Iago Rodrigues |

***

### 1. Descrição

Este caso de uso permite ao gerente que aprove ou reprove um cadastro de um fornecedor no sistema.

### 2. Ator
Gerente

***

### 3. Pré-condições
O usuário deve estar cadastrado com uma conta do tipo "Gerente"

***

### 4. Pós-condições
As solicitações de cadastro de fornecedores irão permitir que a conta entre em vigor caso seja aprovada ou não entre em vigor caso seja reprovada.

***

### 5. Fluxo de Eventos

#### 5.1 Fluxo Principal
>P1: O ator clica na opção de aprovar cadastro de fornecedores no sistema <br>
>P2: O sistema mostra uma lista com todas as solicitações ainda não resolvidas de cadastro de fornecedores. <br>
>P3: O ator seleciona um fornecedor e aprova o seu cadastro. <br>
>P4: O sistema mostra uma mensagem informando que aquela conta foi aprovada e já está em vigor. <br>

#### 5.2 Fluxo Alternativo

##### A1. Cadastro Recusado.
>A1.1: No passo P3 do fluxo principal, caso o ator em vez de aprovar ele escolhe a opção de reprovar o cadastro.<br>
>A1.2: O sistema informa que aquela solicitação de cadastro foi rejeitada.<br>

#### 5.3 Fluxo de Exceção
Não se aplica.
***

