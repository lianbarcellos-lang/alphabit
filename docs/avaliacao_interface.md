# Avaliacao de Interface - GeekTop

## Objetivo

Registrar uma avaliacao simples da interface do GeekTop com base em heuristicas de usabilidade. Este documento cobre o tema "Avaliacao de Interface de Usuario" do plano de aulas.

## Metodo

Foi usada uma avaliacao heuristica inspirada em Nielsen, analisando os principais fluxos:

- eventos;
- detalhe do evento;
- compra/carrinho;
- reservas/QR Code;
- painel administrativo;
- programacao interna;
- mapa de stands.

## Avaliacao Heuristica

| Heuristica | Evidencia no GeekTop | Status |
| --- | --- | --- |
| Visibilidade do status | Mensagens de sucesso/erro em login, inscricao, carrinho, check-in e ADM | Bom |
| Compatibilidade com mundo real | Termos como evento, ingresso, carrinho, reserva, check-in, stand e programacao | Bom |
| Controle e liberdade | Usuario pode remover item, alterar ingresso, cancelar inscricao e voltar aos eventos | Bom |
| Consistencia | Cards, botoes e formularios seguem identidade visual unica | Bom |
| Prevencao de erros | Limites de quantidade, assentos ocupados, cupom validado, check-in duplicado bloqueado | Bom |
| Reconhecimento | Eventos, filtros e detalhes ficam visiveis sem exigir memorizacao | Bom |
| Flexibilidade | Busca, filtros, card clicavel e carrossel de destaques | Bom |
| Estetica minimalista | Foram removidos textos, botoes e secoes redundantes | Bom |
| Recuperacao de erros | Mensagens aparecem, mas poderiam ter instrucoes mais especificas em alguns casos | Parcial |
| Ajuda/documentacao | README e docs explicam projeto e operacao | Bom |

## Problemas encontrados e tratados durante o projeto

| Problema | Tratamento |
| --- | --- |
| Fluxo de compra exigia ir para pagina separada de assentos | Compra foi movida para o detalhe do evento |
| Cards tinham botoes duplicados | Ficou apenas `Ver ingressos` |
| Home e Eventos eram redundantes | Cliente passou a usar eventos como pagina principal |
| Recuperacao de senha nao tinha e-mail real | Fluxo foi removido da interface |
| Mapa de stands ficou complexo | Refeito para planta, linhas, drag/drop e organizacao automatica simples |
| Destaques sem controle ADM | ADM passou a escolher eventos destacados |

## Riscos restantes

| Risco | Impacto | Mitigacao recomendada |
| --- | --- | --- |
| Acessibilidade incompleta | Perda de nota em IHC e dificuldade para leitores de tela | Ajustar `aria-label`, modais e validar contraste |
| Excesso de informacao no ADM | Pode confundir operador novo | Manter paineis separados e textos curtos |
| Carrossel automatico | Pode distrair usuarios sensiveis a movimento | Avaliar pausa/controle manual em melhoria futura |
| Mapa de stands manual | Pode exigir ajuste fino do ADM | Manter organizacao automatica e drag/drop |

## Roteiro de teste de usabilidade sugerido

| Tarefa | Sucesso esperado |
| --- | --- |
| Encontrar um evento por categoria | Usuario usa filtro/busca e abre detalhe |
| Comprar 1 ingresso | Usuario adiciona ao carrinho e finaliza reserva |
| Abrir QR Code | Usuario encontra reserva e amplia o QR Code |
| Inscrever-se em atividade | Usuario escolhe lugar no modal e confirma |
| Criar atividade no ADM | Admin seleciona evento, define capacidade e salva |
| Organizar stands no ADM | Admin cria stand, escolhe linha e posiciona no mapa |

## Conclusao

A interface evoluiu para um fluxo mais direto e coerente. O ponto mais importante para uma proxima revisao e acessibilidade formal, principalmente navegacao por teclado, contraste e nomes acessiveis em controles simbolicos.
