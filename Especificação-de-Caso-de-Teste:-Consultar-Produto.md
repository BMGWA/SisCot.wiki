### Histórico de Revisão
| Data | Versão | Descrição | Autor(es) |
| :--: | :--: | :--: | :--: |
| 11/09/2015 | 1.0 | Elaboração Inicial | Iago Rodrigues |

***

### TestCase 1 – Consultar produtos com produto registrados na aplicação
>**Descrição**: Neste caso de teste será testado se quando a aplicação tiver produtos já registrados, eles serão listados quando o usuário quiser consultar, mostrando os dados: nome, descrição e categoria.<br>
>**Pré-condições**: Estar logado na aplicação com uma conta do tipo “Gerente”. Possuir produtos previamente cadastrados na aplicação.<br>
>**Pós-condições**: Listagem de todos os produtos cadastrados na tela, com seus respectivos dados.<br>
>**Dados requeridos**: Nenhum.<br>

| Passo # | Ações do passo | Resultado esperado |
| :--: | :--: | :--: |
| 1 | O usuário escolhe a opção de consultar produto. |O sistema mostra uma página com uma lista de todos os produtos cadastrados e seus dados. |

***

### TestCase 2 – Consultar produtos com nenhum produto registrado na aplicação

>**Descrição**: Neste caso de teste será testado se quando o usuário selecionar a opção de consultar produtos, e não houver nenhum produto cadastrado na aplicação, será disponibilizado apenas uma tela informando que não existe produtos cadastrados.<br>
>**Pré-condições**: Estar logado na aplicação com uma conta do tipo “Gerente”. Não possuir nenhum produto registrado na aplicação.<br>
>**Pós-condições**: Tela informando que não existe produtos cadastrados.<br>
>**Dados requeridos**: Nenhum<br>

| Passo # | Ações do passo | Resultado esperado |
| :--: | :--: | :--: |
| 1 | O usuário escolhe a opção de consultar produto. | O sistema mostra uma página informando que não existe produtos cadastrados |
