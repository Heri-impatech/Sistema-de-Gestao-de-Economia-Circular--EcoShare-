# Sistema de Gestão de Economia Circular (EcoShare)
 Repositório com o objetivo de apresentar o trabalho desenvolvido na disciplina de Banco de Dados.

 Desafio passado pelo professor para trabalharmos com SQL e desenvolver uma gestão de negócio adequada.
 Logo mais irei inserir os dados

# EcoShare - Sistema de Gestão de Economia Circular

Projeto desenvolvido para a disciplina **Introdução a Bancos de Dados (MC24 - 2026)**.

O objetivo do projeto é projetar e implementar um **banco de dados completo** para uma plataforma de economia circular chamada **EcoShare**, que permite o compartilhamento, aluguel e doação de itens entre usuários, incentivando a sustentabilidade e a redução do consumo.

---

# Visão Geral

A plataforma **EcoShare** conecta pessoas e organizações interessadas em compartilhar recursos físicos, como:

- ferramentas
- eletrônicos
- equipamentos
- utensílios diversos

O sistema permite que usuários disponibilizem itens para **empréstimo, aluguel ou doação**, registrando todo o histórico de transações, avaliações e manutenções.

O projeto cobre todas as etapas do desenvolvimento de um banco de dados relacional:

- Modelagem Conceitual
- Modelagem Lógica
- Normalização
- Implementação SQL
- Segurança e Controle de Acesso

---

# Cenário do Sistema (Mini-Mundo)

O banco de dados foi projetado para gerenciar os seguintes componentes principais:

## Usuários
Usuários podem ser:

- Pessoas físicas
- Organizações
- Cooperativas

Cada usuário possui informações de identificação e participa de transações dentro da plataforma.

---

## Inventário de Itens

Itens cadastrados possuem:

- categoria
- descrição
- estado de conservação
- imagens
- disponibilidade

Os itens podem ser disponibilizados para empréstimo, aluguel ou doação.

---

## Transações

As transações registram interações entre usuários envolvendo itens, incluindo:

- empréstimos
- aluguéis
- doações

Cada transação armazena:

- data de retirada
- previsão de devolução
- status da transação

---

## Avaliações

Após uma transação, os usuários podem avaliar uns aos outros através de:

- nota
- comentário

Esse mecanismo cria um **sistema de reputação dentro da plataforma**.

---

## Manutenção de Itens

Itens podem passar por manutenção ao longo do tempo.

O sistema registra:

- histórico de reparos
- datas
- descrição da manutenção
- impacto na disponibilidade do item

---

# Estrutura do Projeto
