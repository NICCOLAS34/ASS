# Requisitos funcionais — Truco WB

Versão 1.0. IDs preservados do levantamento original. Consulte [regras de negócio](01-regras-de-negocio.md).

**Prioridade original:** P1 essencial, P2 importante, P3 evolução. **Escopo:** Local = MVP solo; MP = multiplayer futuro; Futuro = funcionalidade adicional; Parcial = adaptação local, sem suporte completo ao requisito original. A classificação não equivale a uma certificação de testes.

| ID | Requisito | Prioridade | Escopo |
|---|---|---|---|
| RF01 | Informar nome ou apelido. | P1 | Futuro |
| RF02 | Criar sala. | P1 | MP |
| RF03 | Gerar código único de sala. | P1 | MP |
| RF04 | Entrar em sala por código. | P1 | MP |
| RF05 | Selecionar modalidade individual ou duplas. | P1 | MP |
| RF06 | Exibir participantes da sala. | P1 | MP |
| RF07 | Organizar equipes. | P1 | Parcial: duplas fixas |
| RF08 | Validar número de participantes antes de iniciar. | P1 | MP |
| RF09 | Criador inicia partida. | P1 | MP |
| RF10 | Sair da sala antes do início. | P1 | MP |
| RF11 | Criar e inicializar partida. | P1 | Local |
| RF12 | Gerar 40 cartas. | P1 | Local |
| RF13 | Embaralhar automaticamente. | P1 | Local |
| RF14 | Selecionar vira. | P1 | Local |
| RF15 | Identificar manilhas. | P1 | Local |
| RF16 | Distribuir três cartas por participante. | P1 | Local |
| RF17 | Exibir apenas cartas autorizadas. | P1 | Local (interface) |
| RF18 | Identificar turno atual. | P1 | Local |
| RF19 | Exibir placar. | P1 | Local |
| RF20 | Exibir valor vigente da mão. | P1 | Local |
| RF21 | Exibir rodada atual. | P1 | Local |
| RF22 | Alternar distribuidor. | P1 | Local |
| RF23 | Selecionar e jogar carta. | P1 | Local |
| RF24 | Validar autorização de jogada. | P1 | Local |
| RF25 | Retirar carta jogada da mão do participante. | P1 | Local |
| RF26 | Permitir carta escondida quando autorizada. | P1 | Local |
| RF27 | Exibir cartas na mesa, preservando ocultas. | P1 | Local |
| RF28 | Atualizar turno após jogada válida. | P1 | Local |
| RF29 | Calcular força das cartas. | P1 | Local |
| RF30 | Identificar vencedor ou empate de rodada. | P1 | Local |
| RF31 | Aplicar desempates. | P1 | Local |
| RF32 | Identificar vencedor da mão. | P1 | Local |
| RF33 | Atualizar pontuação. | P1 | Local |
| RF34 | Iniciar automaticamente nova mão quando necessário. | P1 | Parcial: motor prepara nova mão mediante avanço pela interface |
| RF35 | Solicitar truco. | P1 | Local |
| RF36 | Solicitar seis, nove e doze. | P1 | Local |
| RF37 | Notificar pedido de aumento. | P1 | Local |
| RF38 | Aceitar aumento. | P1 | Local |
| RF39 | Recusar aumento (correr). | P1 | Local |
| RF40 | Contra-aumentar. | P1 | Local |
| RF41 | Bloquear cartas durante pedido pendente. | P1 | Local |
| RF42 | Atualizar valor ao aceitar. | P1 | Local |
| RF43 | Encerrar mão e pontuar após recusa. | P1 | Local |
| RF44 | Identificar mão de onze. | P1 | Local |
| RF45 | Mostrar cartas do parceiro autorizado. | P1 | Local |
| RF46 | Aceitar ou recusar mão de onze. | P1 | Local |
| RF47 | Identificar mão de ferro. | P1 | Local |
| RF48 | Ocultar cartas na mão de ferro. | P1 | Local |
| RF49 | Selecionar carta no escuro. | P1 | Local |
| RF50 | Revelar vira no momento correto. | P1 | Local |
| RF51 | Bloquear aumentos em mãos especiais. | P1 | Local |
| RF52 | Identificar equipe vencedora. | P1 | Local |
| RF53 | Encerrar partida ao atingir a meta. | P1 | Local |
| RF54 | Exibir resultado final. | P1 | Local |
| RF55 | Sincronizar ações e estado público entre clientes. | P1 | MP |
| RF56 | Exibir mensagens de ações inválidas. | P1 | Parcial: ações indisponíveis são bloqueadas; motor rejeita inválidas |
| RF57 | Identificar desconexão. | P1 | MP |
| RF58 | Reconectar e recuperar estado. | P2 | MP |
| RF59 | Solicitar revanche. | P2 | Parcial: reiniciar partida local |
| RF60 | Consultar regras do jogo. | P2 | Futuro: documentação externa disponível |
| RF61 | Chat entre participantes. | P3 | Futuro |
| RF62 | Histórico persistente de partidas. | P3 | Futuro |
| RF63 | Ranking. | P3 | Futuro |
| RF64 | Jogar contra participantes controlados pelo sistema. | P3 | Local (promovido a essencial no MVP solo) |

## Requisitos específicos do modo solo

| ID | Requisito | Prioridade |
|---|---|---|
| RF65 | Criar partida local com um humano, um bot parceiro e dois bots rivais. | P1 |
| RF66 | Bots executam jogadas automaticamente, respeitando o mesmo motor de regras. | P1 |
| RF67 | Humano decide pela dupla nos pedidos e na mão de onze; bots decidem pelos rivais. | P1 |
| RF68 | Permitir executar o HTML autocontido sem servidor ou instalação. | P1 |
| RF69 | Exibir registro dos acontecimentos da partida. | P1 |

## Critérios de aceitação centrais

- Distribuição: 12 cartas distintas para quatro participantes e uma vira distinta.
- Jogada: carta do jogador da vez é consumida; tentativa inválida não muda o estado.
- Aumento: recusa de nove após seis confirmado dá seis pontos ao solicitante.
- Empates: duas rodadas empatadas levam à terceira; três empates favorecem o distribuidor.
- Mão de onze: apenas a equipe com 11 decide; recusa dá um ponto ao adversário.
- Mão de ferro: esconder cartas e vira, revelar vira após quatro jogadas iniciais, manter cartas restantes no escuro.
- Encerramento: ao atingir pelo menos 12 pontos, impedir novas jogadas até reiniciar.
