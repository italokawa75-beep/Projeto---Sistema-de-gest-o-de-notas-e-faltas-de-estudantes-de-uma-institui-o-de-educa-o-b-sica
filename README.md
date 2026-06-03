# Sistema Acadêmico

## Descrição do Projeto

O Sistema Acadêmico é uma aplicação desenvolvida em Python com o objetivo de auxiliar no controle e gerenciamento de informações escolares. O sistema permite cadastrar alunos, registrar notas e faltas por disciplina e acompanhar o desempenho acadêmico de cada estudante de forma simples e organizada.

O projeto foi desenvolvido utilizando conceitos fundamentais de programação, como variáveis, listas, dicionários, estruturas de decisão, estruturas de repetição e funções. Além disso, busca simular algumas das principais atividades realizadas por sistemas acadêmicos utilizados em instituições de ensino.

## Objetivo

O principal objetivo do sistema é facilitar o acompanhamento do rendimento escolar dos alunos, permitindo que professores ou responsáveis registrem informações importantes e obtenham rapidamente a situação acadêmica de cada estudante.

## Funcionalidades

### Cadastro de Alunos

Permite registrar novos alunos no sistema, armazenando informações como nome e série/ano escolar.

### Registro de Notas

Permite cadastrar as notas dos quatro bimestres para cada disciplina disponível no sistema. As notas são validadas para garantir que estejam dentro da faixa permitida.

### Registro de Faltas

Possibilita registrar a quantidade de faltas dos alunos em cada disciplina, mantendo um controle da frequência escolar.

### Consulta da Situação Acadêmica

Exibe um relatório contendo:

* Notas dos quatro bimestres;
* Total de pontos obtidos;
* Frequência do aluno;
* Situação final em cada disciplina.

## Regras de Negócio

O sistema utiliza as seguintes regras para determinar a situação do aluno:

* O aluno deve obter pelo menos **20 pontos** na soma das notas dos quatro bimestres.
* O aluno deve possuir frequência mínima de **75%**.
* Caso não atinja a pontuação mínima, será reprovado por nota.
* Caso não alcance a frequência mínima, será reprovado por faltas.

## Disciplinas Disponíveis

O sistema trabalha com as seguintes disciplinas:

* Matemática
* Português
* História
* Geografia

## Estruturas de Programação Utilizadas

Durante o desenvolvimento foram utilizados diversos conceitos da linguagem Python:

* Funções para organizar as funcionalidades;
* Listas para armazenamento de dados;
* Dicionários para estruturar as informações dos alunos;
* Estruturas de repetição (`for` e `while`);
* Estruturas condicionais (`if`, `elif` e `else`);
* Tratamento de erros com `try` e `except`;
* Manipulação de entradas fornecidas pelo usuário.

## Como Executar o Sistema

1. Instale o Python 3 em seu computador.
2. Abra o terminal na pasta do projeto.
3. Execute o arquivo principal:

```bash
python sistema_academico.py
```

4. Utilize o menu principal para navegar entre as opções disponíveis.

## Considerações Finais

Este projeto foi desenvolvido com finalidade educacional, visando aplicar os conhecimentos adquiridos em lógica de programação e desenvolvimento em Python. Além de demonstrar o uso de estruturas de dados e controle de fluxo, o sistema oferece uma simulação prática de um ambiente acadêmico simplificado, permitindo o gerenciamento básico de alunos, notas e frequência escolar.
