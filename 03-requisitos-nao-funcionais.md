# Requisitos não funcionais — Truco WB

Versão 1.0. Metas de engenharia propostas no levantamento inicial, não regras oficiais. A versão local usa HTML5, CSS3 e TypeScript compilado para JavaScript. Não exige React, servidor, banco de dados ou internet.

| ID | Categoria | Requisito | Aplicabilidade |
|---|---|---|---|
| RNF01 | Desempenho | Processar e sincronizar 95% das jogadas em até 500 ms sob carga e rede acordadas. | Multiplayer; meta não medida |
| RNF02 | Desempenho | Carregar inicialmente em até três segundos nas condições acordadas. | Meta não medida |
| RNF03 | Segurança | Validar todas as jogadas no servidor. | Multiplayer; motor local não é servidor |
| RNF04 | Segurança | Não transmitir cartas privadas a clientes não autorizados. | Multiplayer; local apenas oculta visualmente |
| RNF05 | Segurança | Comunicação de produção criptografada. | Hospedagem/multiplayer |
| RNF06 | Segurança | Embaralhamento com aleatoriedade apropriada para evitar previsibilidade. | Local usa Web Crypto quando disponível, com fallback Math.random; não garante segurança adversarial |
| RNF07 | Integridade | Processar ações simultâneas sem inconsistências. | Multiplayer; local tem fluxo de eventos |
| RNF08 | Integridade | Todos recebem mesma pontuação e resultados públicos. | Local e multiplayer |
| RNF09 | Usabilidade | Interface clara, simples e ações disponíveis identificáveis. | Local |
| RNF10 | Responsividade | Adaptar a celulares, tablets e computadores. | Local |
| RNF11 | Compatibilidade | Funcionar em versões atuais dos principais navegadores. | Meta; não há certificação abrangente |
| RNF12 | Confiabilidade | Ações inválidas não interrompem a partida. | Local e multiplayer |
| RNF13 | Escalabilidade | Múltiplas salas independentes simultaneamente. | Multiplayer |
| RNF14 | Manutenibilidade | Separar regras de negócio da apresentação. | Local e multiplayer |
| RNF15 | Manutenibilidade | Componentes com responsabilidades definidas. | Local e multiplayer |
| RNF16 | Testabilidade | Testes automatizados de pontuação, manilhas, empates e mãos especiais. | Local e multiplayer |
| RNF17 | Acessibilidade | Textos legíveis, contraste adequado, não depender apenas de cores. | Meta; auditoria formal pendente |
| RNF18 | Disponibilidade | Falha isolada em sala não afeta as outras. | Multiplayer |
| RNF19 | Recuperabilidade | Reconexão restaura estado autorizado. | Multiplayer |
| RNF20 | Observabilidade | Registrar erros e eventos relevantes sem expor dados privados. | Parcial: registro de eventos local; observabilidade de produção futura |
| RNF21 | Concorrência | Impedir processamento duplicado de ações. | Local e multiplayer; protocolo de rede futuro |
| RNF22 | Internacionalização | Interface em português brasileiro. | Local |

## Restrições e validação

O HTML executável é autocontido. Estado de jogo permanece em memória, sem persistência após fechar ou recarregar a página. Bots usam heurísticas, não serviços de IA. A autoridade do jogo é local: o usuário pode inspecionar ou modificar dados com ferramentas do navegador. Não utilizar essa arquitetura como autoridade de uma competição multiplayer.

Os testes do motor estão em `../codigo-fonte/tests/engine.test.cjs`. Métricas de desempenho, segurança de rede, acessibilidade formal, compatibilidade ampla e carga simultânea precisam de validação específica quando aplicáveis.
