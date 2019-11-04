Nome do Projeto: Iuro Ware

Integrantes do Grupo: Antonio Kós, Iuri Costermani, Paulo Sanz e Victor Bustamante

## 1. Introdução

O projeto Iuro Ware é um trabalho feito por estudantes da disciplina Qualidade De Software do curso de Engenharia de Computação na Universidade Federal do Rio de Janeiro. Buscamos com esse trabalho aprender sobre as técnicas de engenharia de software, organização de processos e atividades e qualidade de software.

## 2. Visão Global do Produto

O produto consiste em um ambiente para usuários conversarem e competirem em _minigames_. Ele tem como objetivo ser usado para resolver conflitos de uma forma lúdica. Os participantes jogam simultaneamente uma série de jogos competitivos e a cada jogo um usuário sai vencedor. Ao final da série, o usuário com mais vitórias é eleito o vencedor do conflito.

No sistema, o usuário cria uma sala ou entra em uma já existente. Dentro da sala ele esperará ela conter mais outros 3 usuários. Quando a sala estiver cheia o primeiro jogo começa. As descrições dos jogos se encontra nos _Game Design Documents_ na wiki do projeto. A cada jogo um participante sai vencedor. Os jogos continuam acontecendo até os jogadores decidirem parar de jogar. Ao longo de toda a interação os participantes podem trocar mensagens no chat.

Com o objetivo de criar um ambiente lúdico e divertido para os usuários optamos por utilizar uma estética de websites dos anos 90 e início dos anos 2000 para o nosso projeto. Dessa forma podemos brincar com um humor referencial e nostálgico, evocando memórias positivas, e com um humor absurdista, criando uma aplicação misturando elementos atuais e exageradamente ultrapassados.


## 3. Glossário
* **_Minigame_** Um jogo. Em cada jogo 4 participantes competem entre si e 1 participante sai vitorioso.
* **Sessão de Jogos** É um conjunto de jogos. Esses jogos são servidos continuamente para sala até os jogadores decidirem parar.
* **Sala** É o local onde os usuários entram para conversar no chat e participarem da sessão de jogos.
* **Ranking** Tabela que mostra os usuários da sala e suas respectivas pontuações nos jogos.

## 4. Requisitos Funcionais

* **RF01** O sistema deve permitir que um usuário crie uma sala a partir de um identificador
* **RF02** O sistema deve permitir que um usuário entre em uma sala quando ele fornece um identificador
* **RF03** O sistema deve permitir que usuários em uma mesma sala se comuniquem em um chat
* **RF04** O sistema deve permitir que o usuário jogue _minigames_ com os outros usuários da sala
* **RF05** O sistema deve determinar um vencedor ao final de cada jogo
* **RF06** O sistema deve mostrar aos usuários em uma sala o ranking de vencedores dessa sala
* **RF07** As salas devem conter exatamente quatro participantes para iniciar uma sessão de jogos
* **RF08** O sistema deve permitir que usuário indique que deseja começar a sessão de jogos
* **RF09** O sistema deve finalizar a sala para todos os usuário  quando um usuário sai dela
* **RF10** O sistema deve mostrar o ranking final para os usuários quando uma sala é finalizada

## 5. Requisitos Não Funcionais

* **RNF01** O servidor do sistema será construído em Rust
* **RNF02** O cliente do sistema será feito em Javascript

