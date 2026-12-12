# Testes Unitários · Gestão de Biblioteca

[English](README.md) | **Português**

[![Build and Tests](https://github.com/GabrielCanarin/GabrielSalazar-Turma2-Trabalho01/actions/workflows/node.js.yml/badge.svg)](https://github.com/GabrielCanarin/GabrielSalazar-Turma2-Trabalho01/actions/workflows/node.js.yml)

Testes unitários feitos com Jest para a classe `Biblioteca`, que gerencia livros, membros e empréstimos.

**16 testes · 97% de cobertura de linhas**

## O que é testado

- Adicionar e remover livros e membros
- Buscar livros por id, título, autor, gênero e ano
- Emprestar e devolver livros, incluindo um livro indisponível
- Listar livros disponíveis e emprestados
- Contar livros e membros
- Atualizar as informações de um livro

## Destaques

- Um teste para cada comportamento, com nomes descritivos
- Relatório de cobertura no terminal e no formato LCOV
- CI no GitHub Actions rodando os testes e a cobertura a cada push

## Tecnologias

JavaScript · Jest · Node.js · GitHub Actions

## Como rodar

Requisito: Node.js 20 ou mais recente.

```bash
npm install
npm test           # roda os testes
npm run coverage   # roda os testes com cobertura
```

## Créditos

A classe `Biblioteca` foi disponibilizada por [Leandro Ugioni](https://github.com/ugioni). Os testes foram escritos por mim.
