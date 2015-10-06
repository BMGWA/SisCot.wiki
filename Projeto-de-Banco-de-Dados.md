### Histórico de Atualização
| Data | Versão | Descrição | Responsável |
|:------:|:-------:|:----------------------------------------------------------------------------------:|:------------------:|
| 06/10/2015 | 1.0 | Criação do Documento | Tiago |
| 06/10/2015 | 1.1 | Elaboração do Documento| Tiago |

Modelagem e implementação de um banco de dados relacional, com intuito de atender os requisitos da matéria Desenho de Software, como Projeto final. Elaborado Elaborado pelo Grupo BMGWA.

# Modelo Entidade-Relacionamento
## Verificando Entidades:
1.	FORNECEDOR;
2.	GERENTE
3.	PRODUTO;
4.	COTAÇÃO;

## Atributos das Entidades:

1.	FORNECEDOR: id, cnpj, nome, email, senha, ddd, telefone, endereco, cidade, estado, cep, authorized;
2.	GERENTE: id, username, password;
3.	PRODUTO: id, nome, price, provider, description;
4.	COTAÇÃO: id, managerName, quotationDate;

## 	Identificando Relacionamentos:

### FORNECEDOR ganha PRODUTO;
1 FORNECEDOR ganha 1  PRODUTO;
1 PRODUTO é de 1  FORNECEDOR;
1 FORNECEDOR ganha N PRODUTOS;

### GERENTE cadastra PRODUTO;
1 GERENTE cadastra 1  PRODUTO;
1 PRODUTO é cadastrado por 1  GERENTE ;
1 GERENTE cadastra N PRODUTOS;

### GERENTE cadastra COTAÇÃO;
1 GERENTE cadastra 1  COTAÇÃO;
1 COTAÇÃO é cadastrado por 1  GERENTE ;
1 GERENTE cadastra N COTAÇÕES;

### PRODUTO forma COTAÇÃO;
1 PRODUTO forma 1  COTAÇÃO;
1 COTAÇÃO é formada por 1  PRODUTO ;
1 COTAÇÃO é formada por N PRODUTOS;