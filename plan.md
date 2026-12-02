# AgendaGram — plano das Fases 1 e 2

## Escopo aprovado
O AgendaGram é um painel autenticado, mobile-first e instalável como PWA para organizar e publicar conteúdo em várias contas profissionais do Instagram, sem métricas. O usuário mantém um único login administrativo e cadastra cada perfil como uma conta independente dentro do workspace.

## Fase 1 entregue
- Calendário mensal, painel do dia, criação/edição/duplicação/exclusão, uploads, importação em lote, checklist de stories manuais e horários padrão.
- Datas persistidas como instantes UTC e exibidas em `America/Sao_Paulo`.
- Banco Drizzle/MySQL com usuários, contas, posts, mídias, horários e auditoria.
- Conta selecionada no cabeçalho vincula todas as pautas novas ao perfil correto.

## Fase 2 em implementação
- OAuth server-side da Meta, tokens cifrados no backend e escolha do ativo do Instagram correspondente ao usuário informado.
- Publicação real para feed, carrossel, Reels e Stories elegíveis. Stories manuais permanecem no checklist.
- Containers de mídia, espera de processamento para vídeos, publicação final, permalink, status de erro e até três tentativas.
- Fila idempotente por horário e callback `POST /api/scheduled/instagram-publisher` protegido pelo JWT do scheduler. O registro do Heartbeat e a publicação final dependem de o projeto estar publicado.
- Limite conservador de 100 publicações por conta em janela de 24 horas.
- PWA instalável com manifesto, ícone PNG, cache offline mínimo e abertura em janela própria.

## Arquitetura
- Front-end React + TypeScript com Wouter, tRPC e Tailwind.
- `server/meta.ts`: OAuth, cifragem de tokens, containers e publicação da Meta.
- `server/publisher.ts`: claim idempotente, URLs assinadas, limite, tentativas e persistência do resultado.
- `server/_core/scheduled.ts`: verificação do ticket JWT do scheduler.
- `server/_core/index.ts`: callback agendado e rotas HTTP.
- `server/db.ts` e `drizzle/schema.ts`: fila, tentativas, `publishedAt`, tokens e auditoria.
- `client/public/manifest.webmanifest`, `sw.js` e `agendagram-icon.png`: instalação PWA.

## Limites e dependências externas
A Meta precisa manter o app configurado, o perfil profissional precisa estar autorizado/testador durante o desenvolvimento e os escopos de publicação precisam estar disponíveis para o app. A publicação só ocorre quando a conta está conectada, a mídia tem URL assinada acessível e o token não expirou. A publicação automática no ambiente publicado exige registrar um Heartbeat de um minuto apontando para o callback depois que a versão Fase 2 estiver publicada.

## Direção visual
Agenda operacional: utilitária, clara, acolhedora e orientada a ritmo, com azul `#246BFD` para ações, rosa para criação, amarelo para atenção, verde para confirmação, vermelho para falhas, fundo claro `#F4F5F8`, fundo escuro `#24242B` e Inter.

## Build e entrega
Executar `pnpm check`, `pnpm build`, `pnpm db:push`, iniciar o servidor, conferir saúde e rotas, salvar checkpoint e só então publicar. Após a publicação, criar o Heartbeat e validar primeiro com uma conta de teste antes de usar contas de cliente.
