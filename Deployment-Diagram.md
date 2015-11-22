### Histórico de Atualização
| Data | Versão | Descrição | Responsável |
|:------:|:-------:|:----------------------------------------------------------------------------------:|:------------------:|
| 22/11/2015 | 1.0 | Criação do Documento | Tiago |
| 22/11/2015 | 1.1 | Elaboração da Introdução | Tiago |
| 22/11/2015 | 2.0 | Elaboração do Diagrama | Tiago |
| 22/11/2015 | 2.1 | Contextualização do Diagrama | Tiago |

## 1. Introdução
Diagrama de implantação do relacionamento entre clientes que desejam acessar a aplicação SisCot provida por um servidor.

### 1.1 Finalidade
Tem como finalidade permitir observar e estabelecer relação entre os componentes implantados em servidores.

### 1.2. Definições, Acrônimos e Abreviações
Para acessar Definições, Acrônimos e Abreviações acesse o Glossário

### 1.3. Referências
Este Plano de Itereção foi escrito de acordo com as diretrizes e templates apresentados pelo RUP e estão descritos nas seguintes bibliotecas:
* WThreex: http://www.wthreex.com/rup/
* Universidade de Houston - Clear Lake: http://sce.uhcl.edu/helm/rationalunifiedprocess/

### 1.4. Visão Geral
Os pontos abordados neste documento serão os seguintes ao longo da fase de concepção:
* Servidores
* Clientes
* Protocolos
* Base de Dados

***

# Deployment Diagram

O diagrama a seguir representa a relação entre os pacotes de serviços de implantação fornecidos pelo sistema de cotações. 

![Deploy](http://sistemacot.com.br/Deployment%20Diagram0.png)

Como pode ser visto, este possui um servidor, que contém a aplicação e a API fornecida pelo JAVA pra a utilização de serviços Web.

A aplicação, por sua vez, utiliza uma base de dados mySQL 5.5 com as entidades: Providers, Managers, Products e Quotations.

O cliente, sendo o último módulo, através do browser, pode acessar a aplicação, que por sua vez, está ligada com a base de dados.