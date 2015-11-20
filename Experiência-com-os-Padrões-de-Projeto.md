### Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | --- | :---: |
| 20/11/2015 | 1.0 | Criação do Documento | Tiago Assunção |
| 20/11/2015 | 1.1 | Descrição dos Padrões de Projetos | Tiago Assunção |
| 20/11/2015 | 2.0 | Detalhamento dos Padrões de Projetos GRASP | Tiago Assunção |
| 20/11/2015 | 2.0 | Detalhamento dos Padrões de Projetos GoF | Tiago Assunção |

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

Desta forma, temos que uma cotação contém um relatório, no primeiro caso citado pelo autor.

### GRASP - Low Coupling
Da mesma maneira, quando podemos saber sobre quando existe a necessidade de aplicação de um padrão GRASP - Low Coupling? O Larman traz a questão que gera a necessidade da sua utilização.

* Como reduzir o impacto de modificação?

E para esta pergunta também traz uma resposta conceitual para a resolução deste problema com o padrão Low Coupling: 

* Atribuir responsabilidades de modo que o acoplamento permaneça baixo.

No momento em que esse padrão foi aplicado no projeto, podemos verificar que não há muitas dependências e o acoplamento permanece baixo. Verifique neste diagrama de classes a seguir:

![Digrama de Classes](http://sistemacot.com.br/lowcounling.png)

A confirmação do baixo acoplamento entre os módulos de software foi obtida com o resultado das métricas analisadas a partir do código estático como pode ser visto na figura a seguir:

![Métricas Siscot](http://sistemacot.com.br/metricaslow.png)

### GRASP - Controller
Nosso projeto utilizou o padrão controller, no qual divide as responsabilidades com uma controller por caso de uso. Esse padrão foi utilizado baseado nas soluções levantadas por larman:

* Representa todo o “sistema”, um “objeto raiz”, um dispositivo dentro do qual o software está sendo executado
* Representa um cenário de caso de uso dentro do qual a operação do sistema ocorre.

O qual utilizamos a segunda representação para basear o nosso padrão de implementações. A figura a seguir representa a relação entre os casos de uso e as controllers implementadas:

![Padrão GRASP Controller](http://sistemacot.com.br/controller.png)

### GRASP – High Coehsion
O nosso código foi sempre implementado pensando na alta coesão das classes. Dessa maneira, a fim de verificar se estávamos cumprindo com o proposto, utilizamos uma ferramenta de análise estática de código para aferir a coesão do projeto. Os resultados podem ser vistos na imagem a baixo:

![Métricas de Coesão](http://sistemacot.com.br/coesao.png)

Dessa forma, podemos verificar que a métrica de coesão está alta, demonstrando a eficiência dos padrões GRASP.

### GRASP – Invenção Pura & Indireção

Nossa aplicação necessitava de alguns serviços que não estavam diretamente ligado ao domínio. Desse forma, necessitávamos, de alguma, um processo de executar uma indireção no nosso código sem comprometer a coesão e o acoplamento. Dessa forma, o Larman citava as mesmas necessidades no padrão de Invenção pura e Indireção:

* Responsabilidades técnicas que o software necessita
* Não ferir alta coesão e baixo acoplamento

Um desses exemplos é na execução da atualização da sessão do fornecedor sempre que seus dados forem alterados. É óbvio que a manutenção da sessão não faz parte do domínio, mas sim, uma necessidade técnica. Assim, foi feita a indireção e a invenção pura de acordo com a figura a seguir:

![Invencao pura](http://sistemacot.com.br/invencao.png)

Pode-se ver que foi criada uma classe de Invenção Pura: Login, que também é uma indireção no código. 
O código dessa classe pode ser visto a seguir:

![](http://sistemacot.com.br/codigoinvencao.png)

Como pode ser visto no código, este apresenta todos os updates de atributos de um fornecedor específico.

## 2. Gangue dos Quatro - GoFn
Ao longo do desenvolvimento do projeto SisCot foram identificadas alguns pontos que poderiam ser solucionados com padrões de projeto GoF. Os padrões que aplicamos na nossa aplicação foram:

* Singleton;
* Strategy;
* Facade;

A seguir, será detalhado sobre como esses projetos GoF's foram utilizados dentro da nossa aplicação.

### Singleton
Ao desenvolver o projeto observamos que tínhamos alguns problemas quanto a instanciação de um objeto. Necessitávamos de apenas um objeto único para toda a aplicação. Onde barramos no problema proposto pelo Larman:

* Uma instância da classe é a escolha mais conveniente- trata-se de um “objeto unitário”. 
* Os objetos precisam de um ponto de acesso global e único.

Assim, utilizando a solução do mesmo, tivemos a seguinte solução:

* Definir um método estático da classe que retorne o objeto unitário.
* Utilizar um Padrão GoF Singleton

O autor exemplifica este padrão da seguinte maneira em um diagrama de sequência:
![Singleton Modelagem](http://sistemacot.com.br/singleton.jpg)

Para a modelagem, várias classes conforme o pacote de persistência foi desenhado fazendo conexão com a classe que cria uma instância única para o objeto. O diagrama pode ser visto a seguir:

![Singleton Modelagem](http://sistemacot.com.br/singletonmodelagem.png)

A implementação do método único pode ser visualizada na figura a seguir:
![Singleton Modelagem](http://sistemacot.com.br/singletonimplementacao.png)

### GoF - Strategy
O siscot possuía um problema de que existiam dois relatórios distintos. Caso fosse solicitado pelo fornecedor, deveria ser executado de uma maneira. Caso fosse executado pelo Gerente, deveria ser executada de outra. Porém, ainda sim seria o domínio relatório. Dessa maneira, foi estabelecida uma estratégia para mostrar o relatório para o gerente ou para o fornecedor. A solução proposta segunda Larman é implementar um padrão de projeto GoF - Stratagy. Nosso modelo conceitual de classes para o Stratagy foi representado da seguinte maneira:

![Singleton Modelagem](http://sistemacot.com.br/strategy.png)

Cotação possui dois clientes que são: Gerente e Fornecedor. Este, por sua vez, tem uma agregação com ConsultQuotation. Assim, é assumida uma estratégia para delegar as tarefas as seus filhos de acordo com a necessidade do sistema.

### GoF - Facade
No nosso projeto foi detectado que toda solicitação de requisição feita passava era tratada e chegava diretamente nas controllers para que fossem tratadas. Então, surgiu a dúvida de como era o funcionamento e direcionamento dessas requisições.

Um estudo na documentação do java nas classes referentes à JavaWeb e observamos que possui um padrão de projeto GoF chamado de Facade, que intercepta todas as requisições e as redireciona de acordo com o nome setado no cabeçalho da classe (WebInfo). 

Desenhamos um diagrama conceitual que ilustra a relação que as nossas classes tem com a classe pai HTTPServelt.

![Conceitual Facade](![Singleton Modelagem](http://sistemacot.com.br/facade.png))
