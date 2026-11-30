# Diagrama de classes — Truco WB

## 1. Modelo de domínio original (conceitual)

Modelo de referência para a futura versão multiplayer. Não representa literalmente as classes implementadas no MVP.

```mermaid
classDiagram
    direction TB
    class Jogador {
        UUID id
        String nome
        Boolean conectado
    }
    class Sala {
        UUID id
        String codigo
        StatusSala status
        Modalidade modalidade
        UUID criadorId
        adicionarJogador()
        removerJogador()
        configurarEquipes()
        iniciarPartida()
    }
    class Partida {
        UUID id
        StatusPartida status
        DateTime inicio
        DateTime fim
        iniciar()
        iniciarNovaMao()
        atualizarPontuacao()
        verificarVencedor()
        encerrar()
    }
    class Equipe {
        UUID id
        String nome
        Integer pontuacao
        adicionarPontos()
        atingiuPontuacaoFinal()
    }
    class Participacao {
        UUID id
        Integer posicaoMesa
    }
    class Mao {
        UUID id
        Integer numero
        Integer valorAtual
        TipoMao tipo
        StatusMao status
        Boolean viraRevelada
        iniciar()
        verificarVencedor()
        solicitarAumento()
        encerrar()
    }
    class Rodada {
        UUID id
        Integer numero
        StatusRodada status
        registrarJogada()
        avancarTurno()
        calcularResultado()
        encerrar()
    }
    class Baralho {
        List~Carta~ cartasDisponiveis
        gerar()
        embaralhar()
        retirarCarta()
        distribuirCartas()
    }
    class Carta {
        UUID id
        ValorCarta valor
        Naipe naipe
    }
    class CartasJogador {
        List~Carta~ cartas
        receberCartas()
        possuiCarta()
        removerCarta()
    }
    class Jogada {
        UUID id
        Integer ordem
        Boolean escondida
        DateTime horario
    }
    class PedidoAumento {
        UUID id
        Integer valorAnterior
        Integer valorSolicitado
        StatusPedido status
        aceitar()
        recusar()
        contraAumentar()
    }
    class RegrasTruco {
        <<service>>
        determinarManilhas()
        calcularForcaCarta()
        compararCartas()
        validarJogada()
        validarAumento()
        resolverEmpate()
        determinarTipoMao()
        determinarVencedorMao()
        validarVisibilidade()
    }
    Sala "1" o-- "0..4" Jogador : participantes
    Sala "1" *-- "0..1" Partida : atual
    Partida "1" *-- "2" Equipe
    Equipe "1" *-- "1..2" Participacao
    Participacao "*" --> "1" Jogador
    Partida "1" *-- "0..*" Mao
    Mao "1" *-- "0..3" Rodada
    Mao "1" *-- "1" Baralho
    Mao "1" --> "1" Carta : vira
    Baralho "1" --> "0..40" Carta : disponíveis
    Mao "1" *-- "2..4" CartasJogador
    CartasJogador "*" --> "1" Participacao
    CartasJogador "1" --> "0..3" Carta
    Rodada "1" *-- "0..4" Jogada
    Jogada "*" --> "1" Participacao : autor
    Jogada "*" --> "1" Carta
    Mao "1" *-- "0..*" PedidoAumento
    PedidoAumento "*" --> "1" Equipe : solicitante
    PedidoAumento "*" --> "1" Equipe : destinataria
    Mao "*" --> "1" Participacao : distribuidor
    Rodada "*" --> "1" Participacao : primeiro jogador
    Rodada "*" --> "0..1" Equipe : vencedora
    RegrasTruco ..> Mao
    RegrasTruco ..> Rodada
    RegrasTruco ..> Carta
    RegrasTruco ..> PedidoAumento
```

| Elemento | Responsabilidade |
|---|---|
| Jogador, Sala, Participacao | Identidade, associação à sala, equipe e posição. |
| Partida, Equipe | Ciclo de vida e pontuação. |
| Mao, Rodada | Disputa, ordem das jogadas e resultados. |
| Baralho, Carta, CartasJogador | Distribuição e posse de cartas. |
| Jogada | Ação de jogar uma carta. |
| PedidoAumento | Solicitações e respostas. |
| RegrasTruco | Comparação, validação e resolução do domínio. |

Enumerações conceituais: Modalidade (INDIVIDUAL, DUPLAS); Naipe (PAUS, COPAS, ESPADAS, OUROS); ValorCarta (QUATRO, CINCO, SEIS, SETE, DAMA, VALETE, REI, AS, DOIS, TRES); TipoMao (NORMAL, MAO_DE_ONZE, MAO_DE_FERRO); StatusSala (AGUARDANDO, EM_PARTIDA, ENCERRADA); StatusPartida (AGUARDANDO, EM_ANDAMENTO, FINALIZADA, CANCELADA); StatusMao (PREPARANDO, AGUARDANDO_DECISAO_ONZE, EM_ANDAMENTO, AGUARDANDO_RESPOSTA, FINALIZADA); StatusRodada (AGUARDANDO, EM_ANDAMENTO, EMPATADA, FINALIZADA); StatusPedido (PENDENTE, ACEITO, RECUSADO, CONTRA_AUMENTADO).

## 2. Modelo implementado no MVP solo

Base: `../codigo-fonte/src/engine.ts`. A classe `Game` agrega partida, mão, rodada e placar. `Card`, `Play` e `Result` são tipos TypeScript, e o pedido pendente é um objeto interno, não classes instanciáveis separadas.

```mermaid
classDiagram
    class Game {
        scores
        dealer
        handNo
        hands
        vira
        kind
        phase
        turn
        round
        value
        revealed
        pending
        raiseRight
        elevenTeam
        forcedSeat
        hiddenAllowed
        winner
        startHand()
        nextHand()
        canSee()
        canRaise()
        ask()
        respond()
        decideEleven()
        canPlay()
        play()
        finishHand()
    }
    class Card {
        <<type>>
        string id
        Rank rank
        Suit suit
    }
    class Play {
        <<type>>
        number seat
        Card card
        boolean hidden
    }
    class Result {
        <<type>>
        Team team
        number leader
        Play[] plays
    }
    class PendingOffer {
        <<type>>
        Team from
        Team to
        number seat
        number requested
        number previous
    }
    class DomainFunctions {
        <<module>>
        deck()
        nextRank()
        strength()
        strongest()
        resolveRound()
        resolveHand()
        botStep()
    }
    Game --> Card : vira e cartas
    Game *-- "0..4" Play : rodada atual
    Game *-- "0..3" Result : resultados
    Game *-- "0..1" PendingOffer
    Result --> Play
    Play --> Card
    DomainFunctions ..> Game
    DomainFunctions ..> Card
    DomainFunctions ..> Result
```

`PendingOffer` e `DomainFunctions` são nomes descritivos usados no diagrama para o objeto `pending` e funções do namespace `Truco`; não são declarações de classes no código. Equipes são representadas por `Team = 0 | 1`; posição par pertence à dupla humana, ímpar aos rivais. A UI em `src/ui.ts` usa o motor e controla eventos do navegador e ações dos bots. Não há sala nem servidor no MVP.
