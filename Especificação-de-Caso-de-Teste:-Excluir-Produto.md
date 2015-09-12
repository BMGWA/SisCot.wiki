### Histórico de Revisão
| Data | Versão | Descrição | Autor(es) |
| :--: | :--: | :--: | :--: |
| 11/09/2015 | 1.0 | Elaboração Inicial | Iago Rodrigues |

***

### TestCase 1 – Excluir produto confirmando a exclusão

>**Descrição**: Neste caso de teste será testado se quando o usuário selecionar um produto e confirmar sua exclusão, este produto será realmente apagado da aplicação. <br>
>**Pré-condições**: Estar logado na aplicação com uma conta do tipo “Gerente”. Possuir produtos cadastrados na aplicação.<br>
>**Pós-condições**: O produto selecionado estará apagado da aplicação.<br>
>**Dados Requeridos**: Nenhum.<br>

| Passo # | Ações do passo | Resultado esperado |
| :--: | :--: | :--: |
| 1 | Usuário seleciona o produto que deseja excluir. | O sistema pergunta se o usuário realmente deseja confirma a exclusão daquele produto. |
| 2 | O usuário confirma a exclusão do produto. | O sistema apaga o produto selecionado e informa ao usuário do sucesso da operação. |

***

### TestCase 2 – Excluir produto cancelando a exclusão

>**Descrição**: Neste caso de teste será testado se quando o usuário selecionar um produto para exclusão e depois cancelar ela, o produto permaneça na aplicação.<br>
>**Pré-condições**: Estar logado na aplicação com uma conta do tipo “Gerente”. Possuir produtos cadastrados na aplicação.<br>
>**Pós-condições**: O produto permanece registrado na aplicação.<br>
>**Dados Requeridos**: Nenhum.<br>

| Passo # | Ações do passo | Resultado esperado |
| :--: | :--: | :--: |
| 1 | Usuário seleciona o produto que deseja excluir. | O sistema pergunta se o usuário realmente deseja confirma a exclusão daquele produto. |
| 2 | Usuário cancela a exclusão | O sistema volta a página com a lista de produtos sem ter excluído o produto selecionado |
