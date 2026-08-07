# Multimidia e Hipermidia - GeekTop

## Objetivo

Documentar os recursos de multimidia e hipermidia usados no GeekTop, conforme o plano de aulas.

## Recursos de Multimidia

| Recurso | Uso no projeto |
| --- | --- |
| Imagens de eventos | Capas e banners dos cards/detalhes |
| Carrossel visual | Destaques controlados pelo administrador |
| Planta do evento | Imagem usada como base para mapa de stands |
| QR Code | Imagem gerada para reserva e check-in |
| Previews administrativos | Visualizacao de imagem antes/depois de cadastrar evento |

## Recursos de Hipermidia

| Recurso | Uso no projeto |
| --- | --- |
| Links entre paginas | Cards levam ao detalhe do evento, carrinho e reservas |
| Navegacao por rotas | `/eventos`, `/eventos/{id}`, `/carrinho`, `/reservas`, `/admin` |
| Carrossel clicavel | Evento em destaque leva para o detalhe |
| Mapa interativo | Stands posicionados sobre a planta do evento |
| QR Code | Conecta reserva digital ao processo fisico de entrada |

## Arquivos e tecnologias relacionadas

| Item | Local |
| --- | --- |
| Componentes visuais | `src/Alphabit.App/Components/Pages` |
| CSS da interface | `src/Alphabit.App/Components/**/*.css` e `src/Alphabit.App/wwwroot/app.css` |
| JavaScript de QR Code | `src/Alphabit.App/wwwroot/js/geektop-qr-scanner.js` |
| JavaScript de mapa | `src/Alphabit.App/wwwroot/js/geektop-stand-map.js` |
| Imagens externas ou base64 | Campos `ImagemUrl` e `MapaImagemUrl` |

## Boas praticas aplicadas

| Pratica | Situacao |
| --- | --- |
| Imagens com texto alternativo | Usado nos principais `<img>` |
| Imagens com funcao clara | Capas representam eventos e planta representa local |
| Links com destino previsivel | Cards e botoes levam ao detalhe/compra |
| QR Code ampliavel | Ajuda leitura pela camera |
| Evitar recursos sem proposito | Nao foram adicionados videos ou animacoes pesadas |

## Pontos de atencao

| Ponto | Motivo |
| --- | --- |
| Peso das imagens | Imagens grandes podem prejudicar performance |
| Texto sobre imagem | Precisa contraste suficiente |
| Carrossel automatico | Deve manter controle manual para o usuario |
| Mapas muito visuais | Precisam descricoes textuais ou alternativa acessivel em melhoria futura |

## Realidade Virtual e Aumentada

O plano de aulas menciona Realidade Virtual e Aumentada. O GeekTop nao implementa VR/AR nesta entrega porque o escopo atual e uma plataforma web de eventos, reservas e administracao. Esse tema fica fora do escopo funcional, mas poderia aparecer como melhoria futura para visualizacao imersiva de plantas ou stands.

## Conclusao

O projeto usa multimidia de forma pratica: imagens, banners, mapas e QR Code. A hipermidia aparece na navegacao por links, rotas, carrossel e mapa interativo. O cuidado principal e manter imagens leves, com contraste e texto alternativo.
