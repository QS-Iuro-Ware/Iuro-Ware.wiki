# Diagrama de Caso de Uso
![Diagrama de Caso de Uso](https://github.com/QS-Iuro-Ware/Iuro-Ware/blob/master/docs/dcu.png)

# Criar uma sala
1. Descrição  
Criar uma sala com identificador que não esteja sendo usado.
2. Atores  
Usuário
3. Precondições  
Não existir uma sala com o mesmo identificador no sistema.
4. Fluxo  
4.1. Básico
    * Usuário entra no sistema.
    * Usuário escreve o identificador da sala.
    * Usuário cria a sala.

# Entrar na sala
1. Descrição  
Entrar numa sala que já existe no sistema.
2. Atores  
Usuário
3. Precondições  
Sala já existir no sistema e o usuário possuir o identificador da sala.
4. Fluxo  
4.1. Básico  
    * Usuário entra no sistema.
    * Usuário escreve o identificador da sala.
    * Usuário entra na sala.

# Olhar o ranking
1. Descrição  
Olhar o ranking dos jogadores da sala.
2. Atores  
Usuário
3. Precondições  
Usuário estar numa sala.
4. Fluxo  
4.1. Básico
    * Usuário entra no sistema.
    * Usuário entra numa sala.
    * Usuário olha o ranking da sala.

# Jogar uma sessão de jogos
1. Descrição  
Jogar uma sessão de jogos com os outros usuários de uma sala.
2. Atores  
Usuário
3. Precondições  
Usuário estar numa sala com outros três jogadores.
4. Fluxo  
4.1. Básico
    * Usuário entra no sistema.
    * Usuário entra numa sala.
    * Usuário espera outros três jogadores entrarem.
    * Usuário indica que quer começar o jogo.
    * Usuário espera os outros três jogadores indicarem que querem começar o jogo.
    * Sistema começa a sessão.

# Conversar no chat
1. Descrição  
Mandar mensagens no chat da sala.
2. Atores  
Usuário
3. Precondições  
Usuário estar numa sala.
4. Fluxo  
4.1. Básico
    * Usuário entra no sistema.
    * Usuário entra numa sala.
    * Usuário manda mensagem no chat da sala.

# Sair da sala
1. Descrição  
Sair de uma sala.
2. Atores  
Usuário
3. Precondições  
Usuário estar na sala.
4. Fluxo  
4.1. Básico
    * Usuário entra no sistema.
    * Usuário entra numa sala.
    * Usuário sai da sala.