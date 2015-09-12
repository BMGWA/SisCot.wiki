### Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 11/09/2015 | 1.0 | Criação do Documento | Jonathan Rufino |

***

## 1. Introdução

O documento de Regras de Negócio tem como objetivo descrever restrições existentes no contexto de negócio do cliente. De tal forma que as funcionalidades do sistema são orientadas à essas regras.

***

## 2. Definições das Regras de Negócio

### 2.1. RN01 - Restrição de acesso aos diferentes atores

O Gerente do mercado pode realizar as ações de aprovar cadastro de um fornecedor, como atualizar tais informações, cadastrar produtos, abrir um novo pregão, fazer um pedido de compra, gerar relatórios do pregão, além de acompanhar as ofertas.
Os fornecedores podem solicitar o cadastro, realizar ofertas em um pregão aberto, e receber notificações dos pregões que foi vencedor

### 2.2 RN02 - Cadastro de Fornecedor

A tabela a seguir, mostra as informações necessárias para que o cadastro de um fornecedor seja realizado:

| Campo | Fomato | Obrigatorieade |
| --- | --- | :---: |
| Nome completo | String de até 50 caracteres | Sim |
| CNPJ | Número de 14 dígitos | Sim |
| Email | String de até 150 caracteres | Sim |
| Senha | String de até 20 caracteres | Sim |
| Confirmação de Senha | String de até 20 caracteres (deve ser igual a senha) | Sim |
| DDD principal | Número de 2 dígitos | Sim |
| Telefone principal | Número de 8 dígitos | Sim |
| Endereço | String de até 150 caracteres | Sim |
| Número | Número de até 3 dígitos | Sim |
| Complemento | String de até 50 caracteres | Não |
| Bairro | String de até 50 caracteres | Não |
| Cidade | String de até 50 caracteres | Sim |
| Estado | String de 2 caracteres |Sim |
| CEP | Número de 8 dígitos | Sim |

### 2.3. RN03 - Cadastro de Produto

A tabela a seguir, mostra as informações que cada produto possui:

| Campo | Formato | Obrigatoriedade |
| --- | --- | :---: |
| Código | Número único de 5 dígitos | Sim |
| Nome | String de até 100 caracteres | Sim |
| Preço | Número não inteiro, sem restrição de tamanho | Sim |
| Imagem | Arquivo em formato jpg, jpeg e png | Sim |
| Descrição | Texto de até 400 caracteres | Sim |

### 2.4. RN04 - Aprovar Cadastro de Fornecedor

Para que um fornecedor seja cadastro no sistema, o mesmo deve ter realizado a solicitação de cadastro, preenchendo os devidos campos, e apenas o gerente poderá autorizar ou não o cadastro.

### 2.5. RN05 - Solicitar Fornecimento de Produtos

O gerente só poderá realizar a solicitação de compra de produtos para aqueles fornecedores que tiverem ganho o pregão do respectivo produto. A tabela a seguir mostra as informações necessárias para a solicitação:

| Campo | Formato | Obrigatoriedade |
| --- | --- | :---: |
| Nome do produto | String de até 100 caracteres | Sim |
| Quantidade do produto | Número inteiro, sem restrição de tamanho | Sim |
| Endereço de entrega | String de até 150 caracteres | Sim |

### 2.6. RN06 - Encerrar Pregão

Somente o gerente é capaz de encerrar um pregão, porém isto só é possível caso o mesmo ainda não tenha recebido ofertas. Regra esta inserida para casos em que o pregão tenha sido criado com algum erro.

### 2.7. RN07 - Realizar Ofertas

Somente os fornecedores são capazes de realizarem ofertas em um pregão que esteja em andamento, para isso o fornecedor deve escolher o produto que deseja ofertar e informar um preço. Caso um concorrente oferte um valor inferior, o fornecedor poderá refazer a sua oferta, desde que preencha novamente os dados necessários.

### 2.8. RN08 - Notificação de Pregão

Ao término de um pregão uma notificação deve ser enviada apenas aos fornecedores ganhadores, com as informações dos respectivos produtos no qual obtiveram sucesso no pregão. A tabela a seguir contém as informações presentes na notificação:

| Campo | Tipo | Obrigatoriedade |
| --- | --- | :---: |
| Número do pregão | Número inteiro de 5 dígitos | Sim |
| Lista de Produtos | String de até 100 caracteres para cada produto | Sim |
| Valor dos produtos | Número não inteiro, sem restrição de tamanho, para cada produto | Sim |

## 3. Referências Bibliográficas

http://www.wthreex.com/rup/webtmpl/templates/bm/rup_brul.htm

http://walderson.com/IBM/RUP7/LargeProjects/extend.bus_model/guidances/guidelines/business_rules_E6E7173.html

https://fa7-estagio2-20101.googlecode.com/files/fa7%20-%20template%20-%20Especificacao%20de%20regra%20de%20negocio.doc
