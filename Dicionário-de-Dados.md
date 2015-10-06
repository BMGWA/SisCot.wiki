### Histórico de Atualização
| Data | Versão | Descrição | Responsável |
|:------:|:-------:|:----------------------------------------------------------------------------------:|:------------------:|
| 06/10/2015 | 1.0 | Criação do Documento | Tiago |
| 06/10/2015 | 1.1 | Elaboração do Documento| Tiago |


***


001 - Entidade: COTAÇÃO<br>
Aglomerado de Produtos que o gerente deseja disponibilizar para que os  fornecedores disputem o menor preço.

002 - Entidade: FORNECEDOR<br>
Responsável por visualizar os produtos disponíveis em uma cotação e oferecer o menor preço para este. 

003 - Entidade: Gerente<br>
Responsável pelo mercado, com as responsabilidades de cadastrar um novo produto e uma nova cotação para que os fornecedores possam concorrer a essas.

004 - Entidade: PRODUTO<br>
Representa um produto real, onde o gerente quer comprar este de algum fornecedor. Desta maneira, o gerente o coloca em uma cotação para que os fornecedores ofereçam o menor preço.

005 - Atributo: autorizado<br>
Autoriazação de um fornecedor feita pelo gerente da instituição.

006 - Relação: cadastra<br>
Relacionamento onde um gerente cadastra um produto. 

007 - Relação: cadastra<br>
Relação onde um gerente cadastra uma cotação.

008 - Atributo: cep<br>
Cep de locação do Fornecedor.

009 - Atributo: cidade<br>
Cidade onde reside o fornecedor.

010 - Atributo: cnpj<br>
CNPJ do fornecedor.

011 - Atributo: dataCotacao<br>
Data de abertura de uma cotação, armazenado em forma de data.

012 - Atributo: ddd<br>
DDD do telefone do Fornecedor.

013 - Atributo: descricao<br>
Descrição de um determinado Produto.

014 - Atributo: email<br>
Utilizado para efetuar o login do fornecedor

015 - Atributo: endereco<br>
Endereço do Fornecedor.

016 - Atributo: estado<br>
Estado onde o fornecedor reside.

017 - Relação: forma<br>
Relação onde um ou vários produtos formam uma cotação.

018 - Relação: ganha<br>
Relacionamento que mostra quando um fornecedor ganha um determinado produto de uma Cotação.

019 - Atributo: id<br>
Chave primaria de um fornecedor armazenada como um inteiro.

020 - Atributo: id<br>
Chave primaria de um produto armazenada como um inteiro.

021 - Atributo: id<br>
Chave primaria de uma cotação armazenada como um inteiro.

022 - Atributo: id<br>
Chave primaria de um gerente armazenada como um inteiro.

023 - Atributo: nome<br>
Nome específico de um produto.

024 - Atributo: nome<br>
Nome de identificação do Fornecedor.

025 - Atributo: password<br>
Senha para fazer o login do gerente.

026 - Atributo: preco<br>
Preço de um determinado produto armazenado como inteiro.

027 - Atributo: senha<br>
Senha para fazer o login do gerente.
 
028 - Atributo: telefone<br>
Telefone para contato com o fornecedor.

029 - Atributo: username<br>
Utilizado para efetuar o login do gerente.
