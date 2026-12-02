# Publicação no GitHub

1. Crie um repositório novo no GitHub, preferencialmente **privado**.
2. Não faça upload de `.env`, tokens, App Secret ou arquivos de build.
3. Envie o conteúdo desta pasta para o repositório.
4. No ambiente de execução, copie `.env.example` para `.env` e preencha os valores com segurança.
5. Instale com `pnpm install` e valide com `pnpm check` e `pnpm test`.

O código do AgendaGram mantém o `META_APP_SECRET` somente no backend. O App Secret nunca deve ser colocado no frontend, no README ou no GitHub.
