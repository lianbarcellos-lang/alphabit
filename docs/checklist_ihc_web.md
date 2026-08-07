# Checklist IHC e Web - GeekTop

## Objetivo

Consolidar o que o projeto atende em relacao ao plano de aulas de Desenvolvimento Web e IHC.

## Checklist por tema do plano

| Tema | Evidencia no GeekTop | Status |
| --- | --- | --- |
| IHC | Fluxos de cliente e ADM documentados em `docs/ihc_usabilidade.md` | Atendido |
| Usuarios | Historias de usuario, requisitos, cadastro, login e perfil | Atendido |
| Dispositivos de entrada e saida | Teclado, mouse, toque, camera, upload, QR Code e drag/drop documentados | Atendido |
| Criacao de interface | Blazor, Razor Components, CSS, cards, filtros, carrossel e painel ADM | Atendido |
| Acessibilidade | Documento especifico com checklist e pontos pendentes | Parcial |
| Multimidia e hipermidia | Imagens, banners, QR Code, mapa, links e rotas documentados | Atendido |
| Realidade Virtual e Aumentada | Fora do escopo funcional atual | Nao implementado |
| Avaliacao de interface | Avaliacao heuristica documentada | Atendido em documentacao |
| HTML | Gerado pelos componentes Razor/Blazor | Atendido indiretamente |
| CSS | CSS proprio por componente e `app.css` | Atendido |
| JavaScript | Interop para QR Code e mapa de stands | Atendido |

## Checklist de pontos pendentes

| Prioridade | Pendente | Tipo |
| --- | --- | --- |
| Alta | Adicionar `aria-label` contextual nos botoes `+` e `-` | Codigo |
| Alta | Reforcar semantica do modal de login com `role="dialog"` e `aria-modal` | Codigo |
| Media | Validar contraste com ferramenta WCAG | Validacao |
| Media | Testar navegacao por teclado nos fluxos principais | Validacao |
| Media | Registrar teste com usuario real ou simulado | Processo |
| Baixa | Criar alternativa textual mais rica para o mapa de stands | Acessibilidade futura |

## Checklist de documentos criados

| Documento | Finalidade |
| --- | --- |
| `docs/ihc_usabilidade.md` | Explica principios de IHC e usabilidade |
| `docs/acessibilidade.md` | Lista recursos e pendencias de acessibilidade |
| `docs/avaliacao_interface.md` | Registra avaliacao heuristica da interface |
| `docs/dispositivos_entrada_saida.md` | Documenta entrada e saida no sistema |
| `docs/multimidia_hipermidia.md` | Documenta imagens, links, QR Code e mapa |

## Conclusao

Para documentacao, os temas principais do plano de aulas estao cobertos. Para codigo, ainda existem pequenos ajustes recomendados em acessibilidade, principalmente controles simbolicos, dialogos e validacao de contraste/teclado.
