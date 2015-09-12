### Histórico de Revisão
| Data | Versão | Descrição | Autor(es) |
| :--: | :--: | :--: | :--: |
| 11/09/2015 | 1.0 | Elaboração Inicial | Iago Rodrigues |

***

### TestCase 1 –Alterar produto informando todos os dados no formato correto

>**Descrição**: Nesse caso de teste será testado se, caso o usuário informar todos os campos necessários para a alteração de dados do produto no formato correto, sem repetir o nome de um produto já existente na aplicação, o sistema irá salvar o cadastro daquele produto.<br>
>**Pré-condições**: Estar logado na aplicação com uma conta do tipo “Gerente”. Estar na tela de alteração de dados do produto.<br>
>**Pós-condições**: O produto selecionado terá suas alterações salvas.<br>
>**Dados requeridos**: Nome do produto, Descrição do produto, Categoria.<br>

| Passo # | Ações do passo | Resultado esperado |
| :--: | :--: | :--: |
| 1 | Usuário seleciona qual produto ele deseja alterar. | O sistema mostra uma página com um formulário contendo os dados atuais do produto. |
| 2 | Usuário altera um ou mais dados do produto no formato correto | Os dados aparecem na caixa de texto |
| 3 | Usuário confirma a alteração dos dados do produto | O sistema salva as alterações realizadas no dado do produto |

***

###TestCase 2 – Alterar produto deixando um ou mais atributos em branco

>**Descrição**: Nesse caso de teste será testa se durante a alteração de dados de um produto, caso o usuário deixe uma ou mais informações em branco, o sistema não salve a alteração e informe o usuário do problema.<br>
>**Pré-condições**: Estar logado na aplicação com uma conta do tipo “Gerente”. Estar na tela de alteração de dados do produto.<br>
>**Pós-condições**: A alteração não será salva na aplicação. O sistema informa o usuário que ele deve preencher todos os dados para poder efetivar a alteração.<br>
>**Dados requeridos**: Nome do produto, Descrição do produto, Categoria.<br>

| Passo # | Ações do passo | Resultado esperado |
| :--: | :--: | :--: |
| 1 | Usuário seleciona qual produto ele deseja alterar. | O sistema mostra uma página com um formulário contendo os dados atuais do produto. |
| 2 | Preencher o formulário deixando um ou mais itens em branco. | Os dados preenchidos aparecem na caixa do texto. Os não preenchidos ficam vazio. |
| 3 | Usuário confirma a alteração dos dados do produto | O sistema informa ao usuário que foi deixado um ou mais itens em branco. O sistema não salva a alteração |

***

###TestCase 3 – Alterar produto colocando um nome já existente na aplicação

>**Descrição**: Nesse caso de teste será testado se durante a alteração dos dados de um produto, caso o usuário coloque no campo “nome” um nome de produto que já existe dentro da aplicação, o sistema não salve a alteração e informe o usuário sobre o erro<br>
>**Pré-condições**: Estar logado na aplicação com uma conta do tipo “Gerente”.<br>
>**Pós-condições**: O sistema informa ao usuário que já existe um produto com aquele nome. O sistema não salva a alteração. <br>
>**Dados requeridos**: Nome do produto, Descrição do produto, Categoria. <br>

| Passo # | Ações do passo | Resultado esperado |
| :--: | :--: | :--: |
| 1 | Usuário seleciona qual produto ele deseja alterar. | O sistema mostra uma página com um formulário contendo os dados atuais do produto. |
| 2 | Preencher o formulário completo, informando um nome de produto que já existe dentro da aplicação | Os dados preenchidos aparecem na caixa do texto. |
| 3 | O usuário confirma a alteração dos dados do produto | O sistema informa que  já existe um produto com aquele nome. O sistema não salva a alteração. |
