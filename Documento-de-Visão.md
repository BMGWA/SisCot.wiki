### Histórico de Revisão

| Data | Versão | Descrição | Autor(es) |
| :---: | :---: | :---: | :---: |
| 08/09/2015 | 0.1 | Elaboração Inicial | Iago Rodrigues |
| 09/09/2015 | 0.2 | Levantamento do Problema, Descrição dos Usuários, Definições & Termos & Abreviações  | Jonathan Rufino |

***

## 1. Introdução

### 1.1. Propósito

Este documento tem como objetivo definir a intenção estratégica do programa. Descrevendo as necessidades de alto nível dos usuários, as principais partes interessadas, e as capacidades gerais do sistema necessários estes usuários.

### 1.2. Visão Geral da Solução

O sistema tem por objetivo informatizar a escolha de fornecedores de produtos para um mercado. Esse sistema é capaz de gerar um pregão com produtos solicitados e permite que fornecedores cadastrados ofertem os valores que eles possuem para um ou mais produtos. Assim, o gerente do mercado pode escolher de quais fornecedores ele vai adquirir cada produto.

***

## 2. Problema

### 2.1. Visão Geral

Este projeto beneficiará o mercado através da informatização da escolha de fornecedores, tornando possível a escolha destes sem realizar uma pesquisa presencial, o que consome tempo, além de permitir a participação de fornecedores que antes o mercado não tinha acesso, como por exemplo, um geograficamente distante.

### 2.2. Descrição do Problema

Visto que o gerente do mercado deveria realizar uma pesquisa manual sobre os melhores preços de cada produto que ele necessitava no mercado, isso consumia tempo e esforço do gerente. Além disso, dentro dessa pesquisa estaria apenas os fornecedores que ele tinha acesso.

### 2.3. Levantamento do Problema

| | |
| :---: | :--- |
| O problema de | Procurar fornecedores de produtos de forma manual |
| Que afeta | O gerente do mercado |
| Cujo impacto é | Desperdício de tempo do gerente, e grande esforço |
| Uma solução bem sucedida seria | Um sistema informatizado que permita que os fornecedores indiquem seus preços para os produtos que o gerente tem interesse em comprar |

***

## 3. Descrição dos Usuários

### 3.2. Gerente

É o responsável por montar o pregão, composto pelos produtos que deseja comprar. Possibilitando assim que os interessados em venderem aquele produto possam se manifestar.

### 3.3. Fornecedores

São os vendedores de produtos. Capazes de fornecer ao mercado o produto desejado em grande quantidade.

***

## 4. Stakeholders

Stakeholders são as partes interessadas no projeto. Aqui temos a descrição dos mesmos bem como suas respectivas responsabilidades.

| Nome | Descrição | Responsabilidade |
| :---: | :---: | :---: |
| Equipe de Desenvolvimento | Estudantes da disciplina de Desenho de Software (DS) | Identificar os requisitos e desenvolver uma solução de software que atenda aos mesmos |
| Professora/Orientadora | Professora da disciplina de Desenho de Software (DS) | Orientar a equipe e verificar e validar os artefatos e a solução gerada |
| Gerente do Mercado | Cliente da Equipe de Desenvolvimento | Prover informações do processo de escolha de fornecedor |

***

## 5. Visão Geral do Produto

A implementação do produto permitirá a realização de pregões on-line em tempo real, para que assim o gerente do mercado possa encontrar fornecedores, e obter os melhores preços para cada produto.

### 5.1. Perspectiva do Produto

A solução visa informatizar a atividade de escolha de fornecedores para um mercado, para diminuir o esforço do gerente do mercado, além de expandir as possiblidades de escolha de fornecedores.

### 5.2. Resumo das Capacidades do Sistema

* Cadastro de Fornecedores: Permite o cadastro de vários fornecedores, para que estes possam ofertar seus produtos para o mercado.

* Cadasto de Produtos: Diz respeito ao cadastro dos produtos que o mercado deseja comprar. De tal forma que cada cada fornecedor pode ofertar valores individualmente entre tais produtos.

* Realização de Pregões: Se refere à aberta de uma espécie de leilão. Onde os diversos produtos desejados pelo mercado são listados, e através de lances sucessivos os fornecedores informam o menor valor que estão dispostos a vender tal produto. Ao final do pregão cada produto poderá ter um vencedor diferente. 

* Pedido de Produtos: Com o encerramento do pregão, e os fornecedores definidos, o gerente do mercado poderá solicitar a compra dos produtos, informando quais produtos necessita e a sua quantidade.

* Relatório de Pregões: Ao final do pregão um relatório com todos os lances e os produtos presentes será gerado, para que o gerente possa fazer um acompanhamento das ofertas posteriormente.

***

## 7. Definições, Termos e Abreviações

| Termo | Descrição |
| :---: | :---: |
| DSW | Disciplina de Desenho de Software |
| SisCot | Sistema de Cotações |
| Fornecedor | Empresa capaz de fornecer os produtos solicitados pelos mercado |
| Gerente | Pessoa responsável pela aquisição dos produtos vendidos pelo mercado |
| Pregão | Espécie de Leilão, onde quem oferta o menor valor ganha a disputa |

