# Unit Tests · Library Management

**English** | [Português](README.pt-BR.md)

[![Build and Tests](https://github.com/GabrielCanarin/GabrielSalazar-Turma2-Trabalho01/actions/workflows/node.js.yml/badge.svg)](https://github.com/GabrielCanarin/GabrielSalazar-Turma2-Trabalho01/actions/workflows/node.js.yml)

Unit tests written with Jest for a `Biblioteca` (library) class that manages books, members and loans.

**16 tests · 97% line coverage**

## What is tested

- Adding and removing books and members
- Finding books by id, title, author, genre and year
- Lending and returning books, including a book that is not available
- Listing available and borrowed books
- Counting books and members
- Updating the details of a book

## Highlights

- One test per behavior, with descriptive names
- Coverage report in the terminal and in LCOV format
- CI with GitHub Actions running the suite and the coverage on every push

## Stack

JavaScript · Jest · Node.js · GitHub Actions

## Getting started

Requirements: Node.js 20 or newer.

```bash
npm install
npm test           # run the tests
npm run coverage   # run the tests with coverage
```

## Credits

The `Biblioteca` class was provided by [Leandro Ugioni](https://github.com/ugioni). The tests were written by me.
