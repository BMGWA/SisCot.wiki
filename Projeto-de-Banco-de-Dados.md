### Histórico de Atualização
| Data | Versão | Descrição | Responsável |
|:------:|:-------:|:----------------------------------------------------------------------------------:|:------------------:|
| 06/10/2015 | 1.0 | Criação do Documento | Tiago |
| 06/10/2015 | 1.1 | Elaboração do Documento| Tiago |

Modelagem e implementação de um banco de dados relacional, com intuito de atender os requisitos da matéria Desenho de Software, como Projeto final. Elaborado Elaborado pelo Grupo BMGWA.

# Modelo Entidade-Relacionamento
## Verificando Entidades:
1.	FORNECEDOR;
2.	MARCA;
3.	TIPO_PEÇA;
4.	PEÇA;
5.	VENDA;
6.	BOLETO;
7.	CARTAOCREDITO;
8.	CLIENTE.

## Atributos das Entidades:

•	FORNECEDOR: cdFornecedor, dsFornecedor.
•	MARCA: cdMarca, dsMarca.
•	TIPO_PEÇA: cdTipo, dsTipo.
•	PEÇA: tecido, nomePeça, preço, tamanho, cdEtiqueta.
•	VENDA: dataPagamento, cdVenda.
•	BOLETO: numeroBoleto.
•	CARTAOCREDITO: quantidadeParcela, numCartao, valorCompra.
•	CLIENTE: cpf, telefones, endereço{numero, cidade, bairro}, nomeCliente.

## 	Identificando Relacionamentos:
