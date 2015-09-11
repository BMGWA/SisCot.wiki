##Especificação de Caso de Uso: Alterar Produto

###Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 10/09/2015 | 1.0 | Elaboração Inicial | Iago Rodrigues |

***

### 1. Descrição

Este caso de uso permite ao usuário que altere os dados de um produto já cadastrado.

### 2. Ator
Gerente

***

### 3. Pré-condições
 O usuário deverá estar logado na aplicação com uma conta do tipo "Gerente" para poder usar essa funcionalidade.

***

### 4. Pós-condições
As alterações realizadas pelo usuário estão persistidas no sistema.

***

### 5. Fluxo de Eventos

#### 5.1 Fluxo Principal
>P1: O usuário seleciona a opção de alterar produto.
>P2: O sistema mostra uma lista com os produtos já cadastrados no sistema.
>P3: O usuário seleciona o produto que ele deseja alterar.
>P4: O sistema mostra uma página com os atributos no estado atual do produto selecionado.
>P5: O usuário altera um ou mais dados que ele deseja.
>P6: O sistema faz uma validação dos novos dados. Se estiverem corretos, ele persiste as alterações no banco de dados.

#### 5.2 Fluxo Alternativo

#### 5.3 Fluxo de Exceção

***

### 6. Regras de Negócio

