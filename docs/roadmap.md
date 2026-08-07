# Roadmap - GeekTop

Este roadmap resume as especificacoes do projeto na ordem recomendada de execucao, considerando dependencias entre funcionalidades e o estado atual da implementacao.

## Referencias de arquitetura

Este roadmap deve ser lido junto com:

- `docs/arch.md`: arquitetura conceitual e tecnica do GeekTop.
- `docs/arquitetura.md`: descricao detalhada da arquitetura do projeto em portugues.
- `docs/adr.md`: decisoes arquiteturais e justificativa do motivo de uso de cada tecnologia ou abordagem.
- `docs/vision.md`: visao de produto e direcao do projeto.

A arquitetura conceitual organiza o dominio em cliente, administrador, eventos, reservas, atividades, stands, check-in e avaliacoes. A arquitetura tecnica define como esses conceitos foram implementados usando .NET, Minimal API, Blazor Server, SQLite, Dapper e xUnit.

Legenda:

- Construido: a estrutura da funcionalidade ja foi criada no projeto.
- Implementado: a funcionalidade ja esta funcionando na aplicacao.

| Ordem | Spec | Dependencias | Construido | Implementado | Status |
| --- | --- | --- | --- | --- | --- |
| 1 | Rebranding para GeekTop | Nenhuma | Sim | Sim | Concluido |
| 2 | Vitrine de eventos geek | Rebranding | Sim | Sim | Concluido |
| 3 | Cadastro/login de cliente | Base de usuarios | Sim | Sim | Concluido |
| 4 | Login administrativo | Base de usuarios | Sim | Sim | Concluido |
| 5 | Gestao administrativa de eventos | Login admin | Sim | Sim | Concluido |
| 6 | Catalogo de cidades | Gestao de eventos | Sim | Sim | Concluido |
| 7 | Catalogo de categorias geek | Gestao de eventos | Sim | Sim | Concluido |
| 8 | Imagens/capas de eventos geek | Vitrine e eventos | Sim | Sim | Concluido |
| 9 | Filtros de eventos | Vitrine, cidades e categorias | Sim | Sim | Concluido |
| 10 | Detalhe do evento | Vitrine | Sim | Sim | Concluido |
| 11 | Tipos de ingresso | Eventos | Sim | Sim | Concluido |
| 12 | Escolha de tipo/quantidade de ingresso | Eventos e reservas | Sim | Sim | Concluido |
| 13 | Carrinho | Eventos e tipos de ingresso | Sim | Sim | Concluido |
| 14 | Cupons de desconto | Carrinho | Sim | Sim | Concluido |
| 15 | Finalizacao de reserva | Usuario, evento, carrinho e cupom | Sim | Sim | Concluido |
| 16 | Historico de reservas | Reservas | Sim | Sim | Concluido |
| 17 | Atividades internas | Eventos | Sim | Sim | Concluido |
| 18 | Inscricao em atividades | Atividades e usuarios | Sim | Sim | Concluido |
| 19 | Convidados | Eventos | Sim | Sim | Concluido |
| 20 | Associacao de convidados a eventos | Convidados e eventos | Sim | Sim | Concluido |
| 21 | QR Code da reserva | Reservas | Sim | Sim | Concluido |
| 22 | Check-in manual | QR Code e admin | Sim | Sim | Concluido |
| 23 | Check-in com camera/webcam | QR Code e admin | Sim | Sim | Concluido |
| 24 | Dashboard/relatorio administrativo | Reservas, cupons e eventos | Sim | Sim | Concluido |
| 25 | Avaliacoes pos-evento | Reservas e usuarios | Sim | Sim | Concluido |
| 26 | Media de avaliacoes no evento | Avaliacoes | Sim | Sim | Concluido |
| 27 | Moderacao de avaliacoes | Avaliacoes e admin | Sim | Sim | Concluido |
| 28 | Correcao visual e textos em portugues | Telas implementadas | Sim | Sim | Concluido |
| 29 | Mapa de stands e expositores | Eventos e admin | Sim | Sim | Concluido |
| 29.1 | Organizacao de stands por linhas/setores | Mapa de stands e admin | Sim | Sim | Concluido |
| 29.2 | Edicao e movimentacao de stands entre linhas | Mapa de stands e admin | Sim | Sim | Concluido |
| 29.3 | Precificacao comercial de stands | Mapa de stands | Sim | Sim | Concluido |
| 29.4 | Planta enviada pelo administrador com drag/drop de stands | Mapa de stands e admin | Sim | Sim | Concluido |
| 29.5 | Organizacao automatica de stands por grades compactas visiveis 3x3 e 4x4 | Mapa de stands e admin | Sim | Sim | Concluido |
| 30 | Cards de eventos com link real para detalhe | Vitrine e detalhe | Sim | Sim | Concluido |
| 31 | Deploy Railway com dominio geektop.store | Projeto implementado | Sim | Sim | Concluido |
| 32 | Documentacao final | Projeto implementado | Sim | Sim | Concluido |
| 33 | Documentacao IHC e acessibilidade | Plano de aulas IHC/Web | Sim | Sim | Concluido |
| 34 | Limpeza final de dados de QA | Testes manuais locais | Parcial | Parcial | Opcional |

## Complementos de IHC/Web

Os documentos abaixo conectam o GeekTop ao plano de aulas de Desenvolvimento Web e IHC:

- `docs/ihc_usabilidade.md`: usuarios, fluxos, principios de IHC e decisoes de usabilidade.
- `docs/acessibilidade.md`: recursos existentes, pendencias e checklist de acessibilidade.
- `docs/avaliacao_interface.md`: avaliacao heuristica da interface.
- `docs/dispositivos_entrada_saida.md`: teclado, mouse, toque, camera, upload, QR Code e drag/drop.
- `docs/multimidia_hipermidia.md`: imagens, banners, carrossel, mapa, QR Code e links.
- `docs/checklist_ihc_web.md`: resumo geral por tema do plano de aulas.

## Ordem recomendada para futuras melhorias

1. Revisar documentacao final e manter `docs` atualizada.
2. Fazer uma passada visual completa em Eventos, Detalhe, Mapa de stands, Reservas e Admin.
3. Limpar dados locais de teste antes de apresentacao, se necessario.
4. Adicionar campos literais opcionais do PDF, caso sejam exigidos:
   - `FaixaEtaria`;
   - `Organizadora`.
5. Criar aliases publicos opcionais para categorias, caso a banca exija nomes literais:
   - `GET /api/categorias`;
   - `POST /api/categorias`.

## Regra de conclusao por fase

Cada fase so deve ser considerada concluida quando:

- o projeto compila;
- os testes automatizados passam;
- o fluxo principal continua funcionando;
- a documentacao e atualizada quando houver mudanca relevante.

Comandos de verificacao:

```powershell
dotnet build .\Alphabit.sln
dotnet test .\tests\Alphabit.Tests\Alphabit.Tests.csproj --no-restore
```
