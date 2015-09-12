### Histórico de Revisão
| Data |Versão |Descrição |Autor(es) |
| :--: | :--: | :--: | :--: |
|11/09/2015 | 1.0 | Elaboração Inicial | Iago Rodrigues |

***

### TestCase 1 – Cadastrar produto informando todos os dados no formato correto
>**Descrição**: Nesse caso de teste será testado se, caso o usuário informar todos os campos necessários para o cadastro do produto no formato correto, sem repetir o nome de um produto já existente na aplicação, o sistema irá salvar o cadastro daquele produto.<br>
>**Pré-condições**: Estar logado na aplicação com uma conta do tipo “Gerente”. Estar na tela de cadastro de produto.<br>
>**Pós-condições**: O produto cadastrado estará registrado dentro da aplicação.<br>
>**Dados requeridos**: Nome do produto, Descrição do produto, Categoria.<br>

| Passo # | Ações do passo | Resultado esperado |
| :--: | :--: | :--: |
| 1 | Preencher o formulário de cadastro com todos os dados corretos. |Os dados aparecem na caixa de texto |
| 2 | Usuário confirma o cadastro do produto | O sistema salva o produto e informa o usuário do sucesso da operação. |

***

### TestCase 2 – Cadastrar produto deixando um ou mais atributos em branco
>**Descrição**: Nesse caso de teste será testa se durante o cadastro de um produto, caso o usuário deixe uma ou mais informações em branco, o sistema não salve o registro e informe o usuário do problema.<br>
>**Pré-condições**: Estar logado na aplicação com uma conta do tipo “Gerente”. Estar na tela de cadastro do produto.<br>
>**Pós-condições**: O produto cadastrado não será salvo na aplicação. O sistema informa o usuário que ele deve preencher todos os dados para poder cadastrar.<br>
>**Dados requeridos**: Nome do produto, Descrição do produto, Categoria.<br>

| Passo # | Ações do passo | Resultado esperado |
| :--: | :--: | :--: |
| 1 | Preencher o formulário deixando um ou mais itens em branco. |Os dados preenchidos aparecem na caixa do texto. Os não preenchidos ficam vazio. |
| 2 | Usuário confirma o cadastro do produto |O sistema informa ao usuário que foi deixado um ou mais itens em branco. O sistema não salva o produto cadastrado. |

***

### TestCase 3 – Cadastrar produto com nome já existente na aplicação
>**Descrição**: Nesse caso de teste será testado se durante o cadastro, caso o usuário coloque no campo “nome” um nome de produto que já existe dentro da aplicação, o sistema não salve o cadastro e informe o usuário que aquele produto já existe. <br>
>**Pré-condições**: Estar logado na aplicação com uma conta do tipo “Gerente”. Existir pelo menos um produto cadastrado para poder ser testado essa condição.<br>
>**Pós-condições**: O sistema informa ao usuário que já existe um produto com aquele nome. O sistema não salva o cadastro.<br>
>**Dados requeridos**: Nome do produto, Descrição do produto, Categoria.<br>

| Passo # | Ações do passo |Resultado esperado |
| :--: | :--: | :--: |
| 1 | Preencher o formulário completo, informando um nome de produto que já existe dentro da aplicação | Os dados preenchidos aparecem na caixa do texto. |
| 2 | O usuário confirma o cadastro do produto | O sistema informa que  já existe um produto com aquele nome. O sistema não salva o produto cadastrado. |