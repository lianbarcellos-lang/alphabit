# Acessibilidade - GeekTop

## Objetivo

Registrar os recursos de acessibilidade observados no projeto e os pontos que ainda podem ser melhorados. Este documento atende ao topico "Acessibilidade e seus recursos" do plano de aulas.

## Recursos ja observados no codigo

| Recurso | Evidencia no projeto | Situacao |
| --- | --- | --- |
| Labels em formularios | Login, cadastro, painel ADM, carrinho e minha conta usam `label` associado a campos | Atendido em boa parte |
| Texto alternativo em imagens | Banners, QR Code, mapa/planta e previews usam `alt` | Atendido |
| Nome acessivel em busca | Barra de pesquisa possui `aria-label="Pesquisar eventos"` | Atendido |
| Nome acessivel em carrossel | Carrossel e setas possuem `aria-label` | Atendido |
| Modais com semantica | Modal de mapa e selecao de assentos usam `role="dialog"` e `aria-modal` | Parcial |
| Foco visivel | CSS usa `focus-visible` e `box-shadow` em botoes/cards | Parcial |
| Mensagens de erro/sucesso | Fluxos exibem mensagens visuais de retorno | Atendido |
| Responsividade | Telas usam grids e ajustes responsivos | Atendido em boa parte |

## Checklist de acessibilidade

| Item | Status | Observacao |
| --- | --- | --- |
| Todos os campos importantes possuem label visivel | Parcial | A maioria possui label; revisar campos dinamicos e inputs customizados |
| Imagens informativas possuem `alt` | Sim | Nenhuma imagem principal sem `alt` foi encontrada na checagem |
| Botoes so com icone/simbolo possuem nome acessivel | Parcial | Alguns botoes `+` e `-` ainda podem receber `aria-label` contextual |
| Modais sao identificados como dialogo | Parcial | Modal de login/cadastro ainda pode ser reforcado |
| Foco por teclado e visivel | Parcial | Existe estilo de foco, mas precisa teste manual completo |
| Contraste atende WCAG | Nao verificado | Precisa ferramenta de contraste para confirmar |
| Layout funciona em mobile | Parcial | Ja foi ajustado em varias telas, mas precisa revisao final visual |
| Fluxos criticos podem ser feitos sem mouse | Nao verificado | Precisa teste manual com teclado |

## Pontos de melhoria recomendados

| Prioridade | Melhoria | Tipo |
| --- | --- | --- |
| Alta | Adicionar `aria-label` contextual nos botoes `+` e `-` de quantidade | Codigo |
| Alta | Adicionar `role="dialog"` e `aria-modal="true"` ao modal de login/cadastro | Codigo |
| Media | Testar navegacao por teclado em login, eventos, carrinho, reservas e ADM | Validacao |
| Media | Medir contraste de azul, cinza e texto sobre imagens | Validacao |
| Baixa | Criar texto oculto para leitores de tela em informacoes muito visuais | Codigo |

## Criterio de aceite de acessibilidade

Para considerar acessibilidade revisada:

1. usuario consegue navegar pelos principais fluxos com teclado;
2. foco fica visivel;
3. campos possuem labels;
4. imagens informativas possuem `alt`;
5. botoes de icone possuem nome acessivel;
6. modais informam papel de dialogo;
7. contraste principal e validado por ferramenta.

## Conclusao

O projeto ja possui uma base de acessibilidade, principalmente em labels, textos alternativos e nomes acessiveis em partes importantes. O que falta e transformar essa base em uma revisao completa, com pequenos ajustes no codigo e teste manual de teclado/contraste.
