# Diagrama de Caso de Uso
![Diagrama de Caso de Uso](https://github.com/QS-Iuro-Ware/Iuro-Ware/blob/master/docs/dcu.png)

## Introdução e Glossário
Esse documento descreve os casos de uso do projeto Iuro Ware. Para mais ampla compreensão do sistema referir aos documentos e diagramas presentes na Wiki desse projeto.
* **_Minigame_** Um jogo. Em cada jogo 4 participantes competem entre si e 1 participante sai vitorioso.
* **Sessão de Jogos** É um conjunto de jogos. Esses jogos são servidos continuamente para sala até os jogadores decidirem parar.
* **Sala** É o local onde os usuários entram para conversar no chat e participarem da sessão de jogos.
* **Ranking** Tabela que mostra os usuários da sala e suas respectivas pontuações nos jogos

## Criar uma sala
1. Descrição  
Criar uma sala com identificador que não esteja sendo usado.
2. Atores  
Usuário
3. Precondições  
Não existir uma sala com o mesmo identificador no sistema.
4. Fluxo  
4.1. Básico
    * 4.1.1 Usuário entra no sistema.
    * 4.1.2 Usuário escreve o identificador da sala.
    * 4.1.3 Usuário cria a sala.

## Entrar na sala
1. Descrição  
Entrar numa sala que já existe no sistema.
2. Atores  
Usuário
3. Precondições  
Sala já existir no sistema e o usuário possuir o identificador da sala.
4. Fluxo  
4.1. Básico  
    * 4.1.1 Usuário entra no sistema.
    * 4.1.2 Usuário escreve o identificador da sala.
    * 4.1.3 Usuário entra na sala.
4.2. Alternativo: sala cheia  
    * 4.2.1 Usuário entra no sistema.
    * 4.2.2 Usuário escreve o identificador da sala.
    * 4.2.3 O sistema verifica que sala está cheia: sala já possui 4 usuários.
    * 4.2.3 Usuário não entra na sala

## Olhar o ranking
1. Descrição  
Olhar o ranking dos jogadores da sala.
2. Atores  
Usuário
3. Precondições  
Usuário estar numa sala.
4. Fluxo  
4.1. Básico
    * 4.1.1 Usuário entra no sistema.
    * 4.1.2 Usuário entra numa sala.
    * 4.1.3 Usuário olha o ranking da sala.

## Jogar uma sessão de jogos
1. Descrição  
Jogar uma sessão de jogos com os outros usuários de uma sala.
2. Atores  
Usuário
3. Precondições  
Usuário estar numa sala com outros três jogadores.
4. Fluxo  
4.1. Básico
    * 4.1.1 Usuário entra no sistema.
    * 4.1.2 Usuário entra numa sala.
    * 4.1.3 Usuário espera outros três jogadores entrarem.
    * 4.1.4 Usuário indica que quer começar o jogo.
    * 4.1.5 Usuário espera os outros três jogadores indicarem que querem começar o jogo.
    * 4.1.6 Sistema começa a sessão.
4.2. Alternativo: algum usuário não indica intenção de iniciar o jogo
    * 4.2.1 Usuário entra no sistema.
    * 4.2.2 Usuário entra numa sala.
    * 4.2.3 Usuário espera outros três jogadores entrarem.
    * 4.2.4 Usuário indica que quer começar o jogo.
    * 4.2.5 Algum usuário não indica que quer começar o jogo.
    * 4.2.6 Sistema não começa a sessão.

## Conversar no chat
1. Descrição  
Mandar mensagens no chat da sala.
2. Atores  
Usuário
3. Precondições  
Usuário estar numa sala.
4. Fluxo  
4.1. Básico
    * 4.1.1 Usuário entra no sistema.
    * 4.1.2 Usuário entra numa sala.
    * 4.1.3 Usuário manda mensagem no chat da sala.

## Sair da sala
1. Descrição  
Sair de uma sala.
2. Atores  
Usuário
3. Precondições  
Usuário estar na sala.
4. Fluxo  
4.1. Básico
    * 4.1.1 Usuário entra no sistema.
    * 4.1.2 Usuário entra numa sala.
    * 4.1.3 Usuário sai da sala.