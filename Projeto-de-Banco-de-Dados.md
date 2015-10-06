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