# UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ - UNOCHAPECÓ ESCOLA POLITÉCNICA

# ENGENHARIA DE SOFTWARES

## Equipe (engenheiro e deselvolvedores)
-Paulo Henrique Rodrigues

Unochapeco 04/10/2023

## Descrição de requisitos 1,1

SAC - Sistema de Atendimento de Biblioteca, o sistema se inicia quando o cliente se aproxima do balcão da biblioteca em que o sistema foi implantado e solicita o empréstimo do livro que desejar. O atendente deve realizar um cadastro do cliente caso seja a primeira vez dele solicitando empréstimos, caso contrario ele pode simplesmente  colocar o empréstimo no cadastro do cliente, e informar quando deve ser devolvido o livro.

## Características básicas do sistema

O sistema foi desenvolvido para otimizar o processo de empréstimos e localização de livros de bibliotecas. Isso visa a melhora no dia a dia de bibliotecários e clientes frequentes de bibliotecas para a realização de empréstimos de livros, facilitando a ação de localizar determinados livros e também podendo facilitar o processo de cobrança quando os livros são entregues com atraso.

Os clientes que visitam o estabelecimento desempenham o papel principal na escolha dos livros desejados. O sistema foi projetado para eles com a função de facilitação no processo de empréstimos de livros através de um atendente qualificado. Garantindo uma experiência mais agradável e tranquila para a solicitação de livros. 

### artefatos básicos;
 ### Visão geral:

> O projeto se baseia em um sistema de atendimento a bibliotecas comuns, que faça simples empréstimos de livros.

 ### Clientes:
>  leitores frenéticos.
>  pesquisadores.
>  estudantes.
>  escritores.

 ### funções:
>  o sistema deve ser usado para realizar empréstimos e devoluções de livros ou arquivos de bibliotecas.

## 1.2 Plataforma de desenvolvimento (equipamento do desenvolvedor e ferramentas do sistema).

Será necessário um computador com capacidade mínima de 8GB de RAM, 128GB de SSD, I3, com acesso a internet.

## 1.3 Plataforma de operação ( equipamento do cliente/usuário do sistema).

O SAB requer um computador com Hardware: processador Intel Core I5, 8GB de RAM, disco rígido de 128GB. 
Sistema operacional: Windows 10, macOSX, Ubuntu Linux.
Navegador Web: Google Chrome, Mozilla Firefox, Microsoft Edge, Opera.
Banco de dados: MySQL.

## 1.5.1 Modos de operação (Meios de acesso ao sistema/Arquitetura do sistema)

Modo de operação baseado em navegador web: o sistema é acessado por meio de um navegador web em um dispositivo conectado à internet. Os usuários interagem com o sistema por meio de uma interface web. 
Exemplo: o sistema de empréstimos de livros é acessado por meio de um site, onde os atendentes podem realizar empréstimos através do sistema.

## 1.6 Funções do produto (Funções básicas, R1.1 ..., R1.2 … No geral, o que o sistema deve fazer?)

> 1, Realizar cadastros de usuarios.
> 2, Realizar empréstimos de livros.
> 3, Localizar livros emprestados a clientes.
> 4, Localizar livros que estão dentro do estoque.
> 5, obter informações sobre os livros emprestados e em estoque.
> 6, adicionar livros ao estoque.
> 7, remover livros do estoque.
> 8, Excluir cadastros antigos.
> 9, fazer renovações de livros.

## 1.7 Características dos usuários (identificação da formação dos usuários para suas especialidades no uso do sistema, tal como ensino médio, graduação, especialista, engenheiro, doutor, etc...).

Clientes: Os usuários que acessam o sistema do SAC, tem acesso a determinadas funções limitadas diferente de um atendente, porém eles podem solicitar informações sobre os livros que desejam realizar o empréstimo, o nível de instrução não varia de acordo com o usuário, mas ele pode ser entendido de todos os tipos de instruções acadêmicas para facilitar o atendimento ao cliente.

Atendente/Bibliotecário: o Atendente que tem acesso ao sistema tem a capacidade de realizar funções mais complexas que um cliente, como por exemplo realizar empréstimos, localizar livros em estoque e para outros clientes, adicionar livros ao estoque, realizar cadastros de novos clientes, excluir cadastros antigos e fazer renovações de livros.

## 2.2.1 Diagramas de casos de uso (Modelo UML de Casos de Uso)

![](https://www.plantuml.com/plantuml/img/bP9BJiCm48RtFiKiOS45AWMrWUxOzGHJUmg3_4ZjILHn7HQe1-04kHYJDf0i2XKxsvhv_eUyB89Psk2Di7Y23HUXWE08LaBHSQ0eQRZMlFMSX2p2pMPLtng3LbA61yywGgPH3bjkCCfvzVJgK72BXM1T9ErRCgQgO1sQt1-BS3YHdxZB2QhAc945T_SJOl6j04h19gS3gp-R0lXXpqJr19cVNsIQT5Je5Q4TPu1Ka3IfIzSqTlW65XqM-GMzIpcI9U2efu3zH_z91Heg9I4NOtwOWy0OUW4ryW4XgfEnXZdwdBy_GYRXh2R1JOD3Nu_K9T-grFk_-bASciK_Ur9mHv0kz7GvoDpAjJXdEciOdELPAdRuRry0)

## CÓDIGO PLANTIML

@startuml
title Sistema de Atendimento de Biblioteca (SAB)

actor Cliente
participant Atendente
database Estoque

== Empréstimo de Livro ==

Cliente -> Atendente: Cliente se aproxima com livro
note right: Cliente deseja emprestar um livro

Cliente -> Atendente: Cliente faz cadastro
note right: Cliente fornece informações pessoais

Atendente -> Estoque: Baixa no estoque
note right: Livro é retirado do estoque

== Devolução de Livro ==

Cliente -> Atendente: Cliente retorna livro
note right: Cliente devolve o livro emprestado

Atendente -> Estoque: Devolução no estoque
note right: Livro é devolvido ao estoque

@enduml









