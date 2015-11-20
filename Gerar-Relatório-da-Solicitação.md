##Especificação de Caso de Uso: Gerar Relatório da Solicitação

###Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 10/09/2015 | 1.0 | Elaboração Inicial | Iago Rodrigues |

***

### 1. Descrição

Este caso de uso permite ao gerente que, após encerrado uma solicitação de fornecimento de produto, ele gere um relatório mostrando o gasto total que ele vai ter com esse pregão, bem como quanto ele deve pagar para cada fornecedor que ganhou a oferta por um dado produto.

### 2. Ator
Gerente
Fornecedor
***

### 3. Pré-condições
Uma cotação finalizada pelo gerente
***

### 4. Pós-condições
Relatório disponível para ser consultado pelo gerente ou fornecedor
***

### 5. Fluxo de Eventos
#### 5.1 Fluxo Principal
1. O fornecedor ou o gerente seleciona a opção de visualizar o relatório de uma determinada cotação
2. O sistema fornece dados relacionados a quais fornecedores ganharam cada produto da cotação.

#### 5.2 Fluxo Alternativo
Não se aplica.

#### 5.3 Fluxo de Exceção
Não se aplica
***

### 6. Regras de Negócio
Existem relatórios apenas de cotações fechadas.