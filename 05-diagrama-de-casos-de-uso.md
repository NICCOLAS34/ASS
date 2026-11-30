# Diagrama de casos de uso — Truco WB

## 1. Modelo original multiplayer

Mermaid não possui notação nativa de casos de uso UML; o fluxograma abaixo representa atores, fronteira e associações conceituais. Atores: jogador e criador da sala (especialização de jogador). Operações automáticas são responsabilidades internas, não atores externos.

```mermaid
flowchart LR
    J[Jogador]
    C[Criador da sala]
    C -->|Especialização| J
    subgraph S[Sistema Truco WB]
        UC01([Criar sala])
        UC02([Entrar na sala])
        UC03([Configurar modalidade e equipes])
        UC04([Iniciar partida])
        UC05([Visualizar mesa e placar])
        UC06([Jogar carta])
        UC07([Jogar carta escondida])
        UC08([Solicitar aumento])
        UC09([Responder ao aumento])
        UC10([Decidir mão de onze])
        UC11([Jogar no escuro])
        UC12([Visualizar resultado])
        UC13([Sair da sala])
    end
    J --- UC01
    J --- UC02
    C --- UC03
    C --- UC04
    J --- UC05
    J --- UC06
    J --- UC08
    J --- UC09
    J --- UC10
    J --- UC12
    J --- UC13
    UC07 -.->|extend| UC06
    UC11 -.->|extend| UC06
```

| ID | Caso de uso | Ator | Pré-condição | Resultado |
|---|---|---|---|---|
| UC01 | Criar sala | Jogador | Identificado | Sala criada |
| UC02 | Entrar em sala | Jogador | Sala disponível | Participante adicionado |
| UC03 | Configurar modalidade/equipes | Criador | Antes da partida | Configuração válida |
| UC04 | Iniciar partida | Criador | Sala completa | Partida iniciada |
| UC05 | Visualizar mesa e placar | Jogador | Partida em andamento ou encerrada | Estado autorizado exibido |
| UC06 | Jogar carta | Jogador | Turno e carta válidos | Jogada registrada |
| UC07 | Jogar carta escondida | Jogador | Ocultação permitida | Carta registrada sem revelar valor |
| UC08 | Solicitar aumento | Jogador | Aumento permitido | Pedido pendente |
| UC09 | Responder aumento | Jogador | Pedido adversário pendente | Aceitação, recusa ou contra-aumento |
| UC10 | Decidir mão de onze | Jogador | Equipe com 11 | Mão iniciada ou recusada |
| UC11 | Jogar no escuro | Jogador | Mão de ferro | Carta escolhida sem ver valor |
| UC12 | Visualizar resultado | Jogador | Partida encerrada | Vencedor exibido |
| UC13 | Sair da sala | Jogador | Antes do início | Participante removido |

## 2. Casos de uso do MVP local

Único ator externo: jogador humano. Os três bots são componentes internos, não atores externos. UC01–UC03 e UC13 são exclusivos do futuro multiplayer; UC04 é adaptado para iniciar diretamente quatro participantes fixos.

```mermaid
flowchart LR
    H[Jogador humano]
    subgraph S[Truco WB local]
        A([Iniciar ou reiniciar partida])
        B([Visualizar mesa e placar])
        C([Jogar carta])
        D([Jogar carta escondida])
        E([Solicitar aumento])
        F([Aceitar, correr ou contra-aumentar])
        G([Decidir mão de onze])
        I([Jogar no escuro])
        K([Visualizar resultado])
        L([Avançar para nova mão])
    end
    H --- A
    H --- B
    H --- C
    H --- E
    H --- F
    H --- G
    H --- K
    H --- L
    D -.->|extend| C
    I -.->|extend| C
```

## 3. Fluxos principais

### UC04 — Iniciar partida

Pré-condição: abrir jogo local ou, no modelo multiplayer, sala completa. O sistema inicializa placar, embaralha, define vira, distribui cartas, define o primeiro jogador e inicia a mão. No multiplayer, sala incompleta impede início. Pós-condição: partida em andamento.

### UC06 — Jogar carta

Pré-condição: mão em andamento, turno correto, carta disponível e nenhum pedido pendente. Jogador seleciona carta; motor valida e retira da mão; registra na mesa; avança turno ou calcula resultado da rodada. Se a mão acabar, pontua e verifica a vitória. Ação inválida é rejeitada sem mudança de estado. UC07 e UC11 estendem esse fluxo nas situações autorizadas.

### UC08/UC09 — Solicitar e responder aumento

Pré-condição: mão normal e direito de aumento. O jogador solicita; motor valida e suspende jogadas; equipe rival responde. Aceitação confirma o valor e retoma a mão; recusa atribui o valor anterior ao solicitante e encerra; contra-aumento confirma o valor solicitado e cria pedido oposto. No modo local, humano responde pela dupla e bots pelos rivais.

### UC10 — Decidir mão de onze

Pré-condição: uma equipe tem exatamente 11 pontos. Equipe autorizada vê cartas do parceiro e decide: aceitar (mão vale três) ou correr (rival ganha um). Aumentos são bloqueados.

### UC11 — Jogar no escuro

Pré-condição: 11 a 11. Jogador escolhe posição de carta oculta; motor mostra carta jogada. Após as quatro primeiras jogadas, revela vira e resolve rodada. As demais cartas permanecem ocultas até serem jogadas.
