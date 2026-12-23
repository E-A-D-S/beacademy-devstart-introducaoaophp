# Introdução ao PHP

Aulas e exercícios do primeiro módulo de PHP, da sintaxe básica até um pequeno roteamento de páginas.

## Conteúdo

| Pasta | Assunto |
|---|---|
| `aula01` | Variáveis, constantes e operações |
| `aula03` | Concatenação, operadores lógicos e ternário |
| `aula04` | `if`, `switch` e `match` |
| `aula05` | Laços `while`, `do while` e `for` |
| `aula06` | Arrays e `foreach` |
| `aula07` | Arrays associativos |
| `aula08` | `$_GET`, `$_POST` e `$_SERVER` |
| `aula09` | Rotas e telas separadas |
| `aula10` | Datas, strings e hash de senha |
| `aula11` | Arquivos, diretórios e funções |

## Um exemplo rodando

```console
$ php aula06/frutas-testeforech.php
laranja <br>banana <br>abacaxi <br>maçã <br>melancia <br>morango <br>tangerina <br>

$ php aula10/index.php
7.875
7.1
```

## O que pratiquei

A base da linguagem: tipos, condicionais, laços, arrays, funções, leitura de formulários, gravação em arquivos e o primeiro contato com rotas.

## Tecnologias

PHP 8 (exemplos acima executados no PHP 8.3), com Bootstrap 5.2.0-beta1 por CDN nas páginas que têm tabela.

## Como rodar

```bash
git clone https://github.com/E-A-D-S/beacademy-devstart-introducaoaophp.git
cd beacademy-devstart-introducaoaophp
php aula10/index.php      # exercícios de terminal
php -S localhost:8000     # exercícios de navegador
```

Com o servidor ligado, abra o arquivo desejado, por exemplo http://localhost:8000/aula06/bandas-exercicios.php. São rascunhos de aula: alguns ficaram incompletos.

## Sobre o projeto

Feito em junho de 2022, no curso Devstart (Paylivre e BeAcademy). Projeto de estudo mantido como registro; as versões são as da época.

Em 2026 reorganizei o repositório, revisando os dados de exemplo e a documentação, com IA como ferramenta de apoio nessa revisão.
