# Matriz de rastreabilidade — Truco WB

Relaciona identificadores do levantamento original e extensões do MVP. A classificação de escopo encontra-se nos [requisitos funcionais](02-requisitos-funcionais.md).

| Funcionalidade | Regras de negócio | Requisitos funcionais | Casos de uso |
|---|---|---|---|
| Salas e equipes | RN01–RN08 | RF01–RF10 | UC01–UC04, UC13 |
| Distribuição | RN09–RN14, RN19 | RF12–RF16 | UC04 |
| Manilhas | RN15–RN18 | RF15, RF29 | UC06 |
| Partida e mãos | RN20–RN25, RN36 | RF11, RF19–RF22, RF32–RF34 | UC04, UC05 |
| Turnos | RN26–RN31 | RF18, RF23–RF30 | UC06 |
| Cartas escondidas | RN32–RN34 | RF26–RF27 | UC07 |
| Aumentos | RN37–RN45 | RF35–RF43 | UC08, UC09 |
| Empates | RN46–RN52 | RF30–RF32 | UC06 |
| Mão de onze | RN53–RN59 | RF44–RF46, RF51 | UC10 |
| Mão de ferro | RN60–RN68 | RF47–RF51 | UC11 |
| Integridade | RN69–RN76 | RF17, RF24, RF55–RF58 | Transversal |
| Encerramento | RN21, RN35, RN67, RN74 | RF52–RF54 | UC12 |
| Modo solo | RN03–RN05, RN28, RN45 | RF64–RF69 | UC04–UC12 adaptados |

## MVP

Inclui quatro participantes fixos, motor de regras, bots, mesa responsiva, turnos, manilhas, pontuação, aumentos, empates e mãos especiais. Exclui sala, rede, autenticação, banco de dados, ranking, chat, histórico persistente, corte/queima interativos e tento manual.

## Verificação

O conjunto de testes em `../codigo-fonte/tests/engine.test.cjs` verifica o motor do jogo. Os requisitos de rede, segurança em servidor, carga, desempenho e acessibilidade formal não estão certificados por esses testes.
