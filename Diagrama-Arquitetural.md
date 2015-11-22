### Histórico de Atualização
| Data | Versão | Descrição | Responsável |
|:------:|:-------:|:----------------------------------------------------------------------------------:|:------------------:|
| 22/11/2015 | 1.0 | Criação do Documento | Tiago |
| 22/11/2015 | 1.1 | Elaboração da Introdução | Tiago |
| 22/11/2015 | 2.0 | Elaboração do Diagrama | Tiago |
| 22/11/2015 | 2.1 | Contextualização do Diagrama | Tiago |

## 1. Introdução
Diagrama de relação arquitetural do relacionamento entre os pacotes de serviços da aplicação SisCot provida por um servidor.

### 1.1 Finalidade
Tem como finalidade permitir observar e estabelecer relação entre os componentes utilizados pela aplicação, bem como a sua divisão.

### 1.2. Definições, Acrônimos e Abreviações
Para acessar Definições, Acrônimos e Abreviações acesse o Glossário

### 1.3. Referências
Este Plano de Itereção foi escrito de acordo com as diretrizes e templates apresentados pelo RUP e estão descritos nas seguintes bibliotecas:
* WThreex: http://www.wthreex.com/rup/
* Universidade de Houston - Clear Lake: http://sce.uhcl.edu/helm/rationalunifiedprocess/

### 1.4. Visão Geral
Os pontos abordados neste documento serão os seguintes ao longo da fase de concepção:
* Arquitetura do sistema
* Pacotes Utilizados

***

# 2 Diagrama Arquitetural

O sistema de cotações utilizou um padrão dividido em cinco camadas, sendo que cada uma é responsável por um tipo de funcionalidade.

O pacote de view foi utilizado para apresentar o sistema ao usuário, este, por sua vez, está ligado com a camada de aplicação, que controla os dados vindos da persistência e do domínio.

O pacote de serviço é utilizado pela aplicação para realizar cálculos, validações e funcionalidades estreitamente técnicas, que não fazem parte do domínio.

![Pacotes](http://sistemacot.com.br/diagramapacotes.png)