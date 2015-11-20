### Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 20/11/2015 | 1.0 | Criação do Documento | Tiago Assunção |
| 20/11/2015 | 1.1 | Descrição dos Padrões de Projetos | Tiago Assunção |
| 20/11/2015 | 2.0 | Detalhamento dos Padrões de Projetos | Tiago Assunção |

***

## 1. Introdução

Este documento tem como finalidade deixar transparente os resultados e experiências adquiridos com a utilização de padrões de projeto no Sistema de Cotações.

***

## 2. Padrões de Software para Atribuição de Responsabilidade Geral - GRASP
Ao longo do desenvolvimento do projeto SisCot foram identificadas alguns pontos que poderiam ser solucionados com padrões de projeto GRASP. Os padrões que aplicamos na nossa aplicação foram:

* Creator;
* Low Coupling;
* Controller;
* High Coehsion;
* Invenção Pura & Indireção;
* Polimorfismo.

A seguir, será detalhado sobre como esses modelos GRASP foram utilizados dentro da nossa aplicação.

### GRASP- Creator

No sistema SisCot foi utilizado o padrão Creator na relação entre Cotação e Relatório. Mas em quais casos podemos utilizar este padrão? O Larman responde essa pergunta trazendo este quatro pontos:

* É um criador quando, entre A e B?
    * B contém A, ou agrega A de forma composta.
    * B registra A
    * B usa A de maneira muito Próxima
    * B contém os dados iniciais de A


