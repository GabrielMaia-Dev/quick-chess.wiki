# Arquitetura Geral
O projeto do backend é separado em duas camadas,  a camada de API e a camada de Aplicação, sendo que a camada de API se comunica via interfaces ou classes expostas via configuraçaõ de DI (JsonConverters por exemplo).

```mermaid
graph LR
    API["API\nLida com requisições HTTP e WebSockets"]-- Interfaces ---APP["Aplicação\nLogica principal"]
```


# API
A camada de API é responsavel por se comunicar com o cliente e servir os recursos solicitados.

```mermaid
graph LR
    subgraph Lado do Cliente
    Cliente
    end
    subgraph Lado do Servidor
    F["ASPNET Framework"] --> Controllers
    F --> H["Hub (SignalR)"]
    F --> AE[Arquivos Estáticos]
    end
    Cliente <-- Http / WebSocket ---> F
```

## Controllers
Na aplicação existe apenas um controller que é o [Controller de Autenticação](), nela o cliente pode criar um usuario recebendo um token de autenticação (JWT). A partir desse ponto o cliente pode se conectar a um jogo (Hub).

```mermaid
sequenceDiagram
    box Lado Do Cliente
    actor Cliente 
    end
    box Lado Do Servidor
    participant Controller
    participant Hub
    end
    Note over Cliente,Controller: Autenticação
    Cliente->>Controller: Login Request
    Controller->>Cliente: JWT Token
    Cliente->>Hub: Conectar em um Jogo
    Note over Cliente,Hub: Troca de Mensagens 
    Cliente--)Hub: 
    Hub--)Cliente: 
```

## Hubs
Na aplicação tambem existe apenas um Hub que é o [Hub de Jogos]() ele é responsavel por fazer a comunicação com o usuario. Para o usuario se conectar com o hub primeiro este deve estar eutenticado (Possuir token JWT ao estabelecer conexão com o socket) sendo que a verificação desse token é feito atravez do [UserTokenMiddleware]().

```mermaid
graph LR
    A(("Cliente"))
    M{{"Middleware"}}
    H["Hub"]
    A -- Request --- M
    M -- Request --> H
```

O cliente tambem pode informar um QueryParameter para especificar qual tipo de jogo gostaria de se conectar, este parametro é usado pelo [IGameBridgeFactory]() para criar o GameBridge.


O Hub interage com o Jogo atravez de duas interfaces: [IGameCoordinator](), que Associa um jogador a um jogo ou busca o jogo de um determinado jogador e [IGameBridge]() que é um Bridge para um jogo. Ou seja o hub não conhece a implementaçao dos jogos que hospeda podendo escalar diversos tipos de jogos.

O Hub implementa apenas alguns metodos como por exemplo:

**Sincronizar**: Atualiza o estado do jogo para todos os cliente conectadors a ele (SignalR Group), esse metodo é invocado toda vez que um usuario executa uma ação que gera mudança de estado do jogo.

**Ação (GameAction)**: Executa em um [IGameBridge]() uma ação.

**Notificar**: Notifica para o cliente uma resposta, por exemplo um erro de comando.

**Hooks Conectar/Desconectar**: Ao conectar ou desconectar o hub usa o [IGameCoordinator]() para adicionar ou remover um usuario de um jogo, criando ou destrindo o mesmo se necessário.

## Arquivos Estáticos
Os arquivos estáticos são os arquivos servidos pro cliente, dessa forma o projeto pode ser publicado com apenas uma aplicação executavel contendo frontend e backend.