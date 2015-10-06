### Histórico de Atualização
| Data | Versão | Descrição | Responsável |
|:------:|:-------:|:----------------------------------------------------------------------------------:|:------------------:|
| 06/10/2015 | 1.0 | Criação do Documento | Tiago |
| 06/10/2015 | 1.1 | Elaboração do Documento| Tiago |


***


001 - Entidade: COTAÇÃO
Aglomerado de Produtos que o gerente deseja disponibilizar para que os  fornecedores disputem o menor preço.

002 - Entidade: FORNECEDOR
Responsável por visualizar os produtos disponíveis em uma cotação e oferecer o menor preço para este. 

003 - Entidade: Gerente
Responsável pelo mercado, com as responsabilidades de cadastrar um novo produto e uma nova cotação para que os fornecedores possam concorrer a essas.

004 - Entidade: PRODUTO
Representa um produto real, onde o gerente quer comprar este de algum fornecedor. Desta maneira, o gerente o coloca em uma cotação para que os fornecedores ofereçam o menor preço.

005 - Atributo: autorizado
Autoriazação de um fornecedor feita pelo gerente da instituição.

006 - Relação: cadastra
Relacionamento onde um gerente cadastra um produto. 
007 - Relação: cadastra
Relação onde um gerente cadastra uma cotação.

008 - Atributo: cep
Cep de locação do Fornecedor.

009 - Atributo: cidade
Cidade onde reside o fornecedor.

010 - Atributo: cnpj
CNPJ do fornecedor.

011 - Atributo: dataCotacao
Data de abertura de uma cotação, armazenado em forma de data.

012 - Atributo: ddd
DDD do telefone do Fornecedor.

013 - Atributo: descricao
Descrição de um determinado Produto.

014 - Atributo: email
Utilizado para efetuar o login do fornecedor

015 - Atributo: endereco
Endereço do Fornecedor.

016 - Atributo: estado
Estado onde o fornecedor reside.

017 - Relação: forma
Relação onde um ou vários produtos formam uma cotação.

018 - Relação: ganha
Relacionamento que mostra quando um fornecedor ganha um determinado produto de uma Cotação.

019 - Atributo: id
Chave primaria de um fornecedor armazenada como um inteiro.

020 - Atributo: id
Chave primaria de um produto armazenada como um inteiro.

021 - Atributo: id
Chave primaria de uma cotação armazenada como um inteiro.

022 - Atributo: id
Chave primaria de um gerente armazenada como um inteiro.

023 - Atributo: nome
Nome específico de um produto.

024 - Atributo: nome
Nome de identificação do Fornecedor.

025 - Atributo: password
Senha para fazer o login do gerente.

026 - Atributo: preco
Preço de um determinado produto armazenado como inteiro.

027 - Atributo: senha
Senha para fazer o login do gerente. 
028 - Atributo: telefone
Telefone para contato com o fornecedor.

029 - Atributo: username
Utilizado para efetuar o login do gerente.
