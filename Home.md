# UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ - UNOCHAPECÓ ESCOLA POLITÉCNICA

# ENGENHARIA DE SOFTWARES

## Equipe (engenheiro e deselvolvedores)
-Paulo Henrique Rodrigues

### Unochapeco 04/10/2023

## DESCRIÇÃO TEXTUAL

## SAB (sistema de atendimento de uma biblioteca)

O sistema se inicia quando o cliente se aproxima do balcão com o livro desejado para o empréstimo.
O cliente faz um cadastro para realizar o empréstimo.
O atendente da baixa no estoque de livros da biblioteca.
Após determinado tempo o livro é devolvido para o estoque.

### Personas

-cliente
-atendente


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









