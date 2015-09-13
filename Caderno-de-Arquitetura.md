### Histórico de Atualização
| Data | Versão | Descrição | Responsável |
|:------:|:-------:|:----------------------------------------------------------------------------------:|:------------------:|
| 11/09/2015 | 1.0 | Criação do Documento | Tiago |
| 11/09/2015 | 1.1 | Propósitos e Objetivos do Arquitetura do Sistema | Tiago |
| 13/09/2015 | 1.2 | Arquitetura escolhida e Justificativa | Iago |
## 1. Introdução
Plano de Desenvolvimento de Software reúne todas as informações necessárias ao gerenciamento do projeto. Ele inclui vários artefatos separados, desenvolvidos durante a Fase de Iniciação, e é mantido durante todo o projeto.

### 1.1. Finalidade
A finalidade do Plano de Desenvolvimento de Software é reunir todas as informações necessárias ao controle do projeto. Ele descreve a abordagem dada ao desenvolvimento do software.

O Plano de Desenvolvimento de Software é usado por estas pessoas:

* Pelo gerente de projeto, para planejar a programação do projeto e as necessidades de recursos, e para acompanhar o progresso em relação à programação.

* Pelos membros da equipe do projeto, para compreenderem quais são suas funções, quando elas devem ser executadas e de que outras atividades eles dependem.

### 1.2. Escopo
Este Plano de Desenvolvimento de Software descreve o plano geral a ser usado pelo projeto SisCot, incluindo a implantação do produto. Os detalhes das iterações individuais serão descritos nos Planos de Iteração.
Os planos, conforme está descrito neste documento, baseiam-se nos requisitos do produto definidos no Documento de Visão.

### 1.3. Definições, Acrônimos e Abreviações
Para acessar Definições, Acrônimos e Abreviações acesse o Glossário

### 1.4. Referências
Este Plano de Itereção foi escrito de acordo com as diretrizes e templates apresentados pelo RUP e estão descritos nas seguintes bibliotecas:
* WThreex: http://www.wthreex.com/rup/
* Universidade de Houston - Clear Lake: http://sce.uhcl.edu/helm/rationalunifiedprocess/

### 1.5. Visão Geral
Este Plano de Desenvolvimento de Software contém as seguintes informações:

Visão Geral do Projeto - fornece uma descrição da finalidade, do escopo e dos objetivos do projeto.  Ele também define os produtos que se espera que o projeto libere.

Organização do Projeto - descreve a estrutura organizacional da equipe do projeto.

Processo de Gerenciamento - explica a programação e os custos estimados, define as principais fases e marcos do projeto, e descreve como o projeto será monitorado.

Planos e Diretrizes Aplicáveis - fornecem uma visão geral do processo de desenvolvimento de software, incluindo métodos, ferramentas e técnicas a serem seguidas.

## 2. Objetivos arquiteturais

### 2.1 Tipo de Arquitetura - MVC
A arquitetura usada no projeto é a MVC (Model - View - Controller).<br>
Esta Arquitetura possui a filosofia de dividir a aplicação em camadas, onde o usuário irá interagir apenas com a camada de View. A view por sua vez se comunica com a Controller, que vai ser responsável por fazer a ponte entre a camada de View e Model. A model é onde existe as regras de negócios do contexto.<br>
Essa arquitetura existe para incentivar a reutilização de código e separação de conceitos. Assim, se uma aplicação possui as mesmas regras de negócio que outra, mas precisa ser tratada de forma diferente, grande parte da model de uma aplicação pode ser reutilizada na seguinte.<br>

## 3. Escolha da Arquitetura
Essa arquitetura foi escolhida pela equipe por ser a mais recomendada para aplicações webs e por a equipe já possuir experiência nessa arquitetura.<br>
Além disso, ela facilita o desenvolvimento e manutenção do código no momento em que ela separa os dados de seus layouts, possibilitando assim a reorganização de um sem precisar mudar no outro.

## 4. Estrutura da Arquitetura
![](https://github.com/BMGWA/SisCot/blob/artifacts/images/MVC%20image.png)<br>
Essa é uma imagem ilustrativa da estrutura da arquitetura. Basicamente, ela mostra como cada camada se relaciona com a outra. A view não interage diretamente com a Model ou a DAO. Para isso, ela deve interagir com a controller que esta irá interagir com a Model ou a DAO.