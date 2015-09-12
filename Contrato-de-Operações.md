### Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
| :--: | :--: | :--: | :--: |
| 12/09/2015 | 1.0 | Elaboração Inicial | Iago Rodrigues |

***

### Contrato de Operação 1 - Cadastrar Produto

>**Operação**: CadastrarProduto()<br>
>**Referências Cruzadas**: Caso de Uso-> Cadastrar Produto<br>
>**Pré-Condições**: Estar logado na aplicação com uma conta do tipo "Gerente".<br>
>**Pós-Condições**: Um novo produto foi cadastrado; Uma instância de produto foi criada, com apenas os atributos Nome, Descrição e Categoria.<br>

***

### Contrato de Operação 2 - Alterar Produto

>**Operação**: AlterarProduto()<br>
>**Referências Cruzadas**: Caso de Uso-> Alterar Produto<br>
>**Pré-Condições**: Um produto foi selecionado para ser alterado;<br>
>**Pós-Condições**: As alterações feitas no produto foram salvas; Apenas os atributos Nome, Descrição e Categoria podem ter sido alterados.<br>