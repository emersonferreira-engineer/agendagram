# AgendaGram — resultados das Fases 1 e 2

- [x] **Acesso administrativo e workspace multi-conta**
  - Login protegido via Manus OAuth.
  - Cadastro de várias contas do Instagram com nome, usuário, status e `accountId`.
  - Seleção da conta no cabeçalho e vínculo da pauta ao perfil escolhido.

- [x] **Agenda e edição de conteúdo**
  - Calendário de outubro/2026 a dezembro/2027, navegação mensal e painel do dia.
  - Tipos feed, carrossel, Reels, Story e Story manual.
  - Data/hora em Brasília, legenda de até 2.200 caracteres, notas, mídia, ordenação e status.
  - Upload, conversão JPEG, proporções, importação em lote, checklist e CSV.

- [x] **Conexão oficial por conta**
  - Botão Configurações → Contas do Instagram → Conectar.
  - OAuth server-side da Meta, estado protegido, token cifrado e validade armazenada apenas no backend.
  - Seleção do ativo do Instagram pelo usuário informado, evitando vincular a conta errada.

- [x] **Publicação automática da Fase 2**
  - Publicar feed, carrossel, Reels e Stories elegíveis por containers oficiais da Meta.
  - Esperar processamento de vídeos, publicar o container, guardar ID e permalink.
  - Story manual nunca é enviado automaticamente; permanece no checklist.
  - Itens vencidos entram na fila, são reivindicados de modo idempotente e têm até três tentativas.
  - Limitar a 100 publicações por conta em 24 horas e exibir falhas no painel.
  - `Publicar agora` chama a publicação real, não apenas altera o status local.

- [x] **Scheduler e PWA**
  - Callback `POST /api/scheduled/instagram-publisher` protegido pelo JWT do scheduler.
  - PWA com manifesto, ícone PNG, cache mínimo e modo standalone.
  - O Heartbeat de produção será criado após a publicação da versão que contém o callback.

- [ ] **Validação final controlada**
  - Publicar a versão Fase 2.
  - Criar o Heartbeat de um minuto apontando para o callback publicado.
  - Conectar uma única conta de teste, agendar uma mídia simples e confirmar publicação, permalink, status e tratamento de erro.
  - Só depois liberar as demais contas.
