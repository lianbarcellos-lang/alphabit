# IHC e Usabilidade - GeekTop

## Objetivo

Registrar como o GeekTop aplica conceitos de Interacao Humano-Computador no produto. Este documento conecta o projeto aos temas do plano de aulas de IHC/Web.

## Publico-alvo

| Perfil | Necessidade principal | Como o sistema atende |
| --- | --- | --- |
| Cliente visitante | Encontrar eventos geek de forma rapida | Vitrine com cards, busca, filtros e destaque de eventos |
| Cliente logado | Comprar ingresso e acompanhar reservas | Compra direta no detalhe, carrinho, historico e QR Code |
| Administrador | Gerenciar eventos e operacao | Painel ADM com eventos, cupons, programacao, stands, check-in e relatorios |
| Avaliador/professor | Entender escopo e funcionamento | Documentacao, README, roadmap e checklist de entrega |

## Principios de IHC aplicados

| Principio | Aplicacao no GeekTop |
| --- | --- |
| Visibilidade do status | Mensagens de sucesso/erro em login, carrinho, inscricoes, check-in e painel ADM |
| Correspondencia com o mundo real | Linguagem de eventos: ingresso, carrinho, reserva, QR Code, stand, programacao e check-in |
| Controle do usuario | O usuario pode voltar aos eventos, alterar ingresso, remover item do carrinho e cancelar inscricao |
| Consistencia | Botoes, cards, filtros, formularios e paineis seguem padrao visual semelhante |
| Prevencao de erro | Limite de quantidade, bloqueio de assentos ocupados, validacao de cupom e QR Code unico |
| Reconhecimento em vez de memorizacao | Filtros, cards, labels e informacoes visiveis reduzem necessidade de lembrar dados |
| Flexibilidade | Busca por texto, filtros por cidade/dia/categoria e acesso direto ao detalhe do evento |
| Design minimalista | Remocao de Home redundante, remocao de recuperacao de senha sem provedor e cards mais limpos |

## Decisoes de usabilidade feitas durante o projeto

| Decisao | Motivo |
| --- | --- |
| Compra dentro do detalhe do evento | Reduzir passos e evitar redirecionamento desnecessario para `/assentos` |
| Um unico botao `Ver ingressos` nos cards | Evitar dois botoes com a mesma funcao |
| Cards clicaveis | Facilitar a navegacao sem depender apenas do botao |
| Eventos em destaque em carrossel | Dar visibilidade aos eventos escolhidos pelo ADM |
| Mapa de stands com drag/drop | Tornar a organizacao visual mais compreensivel para o administrador |
| QR Code ampliavel | Facilitar leitura pela camera no momento do check-in |
| Remocao de recuperar senha da UI | Evitar que o usuario encontre fluxo sem e-mail real configurado |

## Fluxos principais observados

| Fluxo | Avaliacao de usabilidade |
| --- | --- |
| Descobrir evento | Busca e filtros ajudam o usuario a reduzir a lista |
| Comprar ingresso | Detalhe do evento concentra informacoes e compra no mesmo contexto |
| Ver reserva | QR Code e dados do ingresso ficam juntos |
| Validar entrada | ADM pode usar camera ou digitacao manual |
| Gerenciar stands | ADM cria linhas, cadastra stands, organiza automaticamente e ajusta manualmente |
| Criar programacao | ADM define atividade, capacidade e o cliente escolhe lugar no modal |

## Pontos ainda melhoraveis

| Ponto | Impacto | Recomendacao |
| --- | --- | --- |
| Acessibilidade de botoes simbolicos | Leitor de tela pode anunciar apenas `+` ou `-` | Adicionar `aria-label` contextual no codigo |
| Modal de login | Pode ser melhor identificado por tecnologia assistiva | Adicionar `role="dialog"` e `aria-modal="true"` no codigo |
| Contraste | Ainda nao foi medido com ferramenta automatica | Validar cores com ferramenta WCAG |
| Teste com usuarios reais | Nao ha registro formal de teste com participantes | Fazer teste rapido com roteiro de tarefas |

## Conclusao

O GeekTop aplica principios basicos de IHC ao reduzir passos, manter feedback visivel, usar linguagem familiar e facilitar controle do usuario. A parte funcional esta forte; a melhoria recomendada e reforcar acessibilidade no codigo e registrar um teste de usabilidade formal.
