# Configuração do Supabase — Lara Iza

Siga esta ordem antes de publicar a nova versão.

## 1. Aplicar o banco de dados

1. Entre no painel do projeto Supabase correto.
2. Abra **SQL Editor** → **New query**.
3. Abra o arquivo `supabase-schema.sql` desta pasta.
4. Copie todo o conteúdo e cole na consulta nova.
5. Clique em **Run** e aguarde a mensagem de sucesso.
6. Se aparecer erro, não publique ainda: copie a mensagem completa para diagnóstico.

O script cria/atualiza tabelas, funções, gatilhos e políticas RLS. Ele usa `CREATE TABLE IF NOT EXISTS` e não apaga os registros existentes de produtos/estoque guardados em `app_state`.

## 2. Conferir autenticação por e-mail

1. No Supabase, abra **Authentication** → **Sign In / Providers** (ou **Providers**).
2. Abra **Email** e confirme que o provedor está habilitado.
3. Decida se a confirmação de e-mail ficará habilitada. Se estiver habilitada, o usuário só conseguirá entrar depois de clicar no link recebido.
4. Em **Authentication** → **URL Configuration**, defina **Site URL** como o endereço principal do Netlify, por exemplo `https://SEU-SITE.netlify.app`.
5. Em **Redirect URLs**, adicione o domínio publicado e, para testes locais, `http://localhost:4173/**`.

Não desative a confirmação de e-mail em produção apenas para contornar um erro de login. Primeiro confirme o endereço e o fluxo de e-mail.

## 3. Conferir as variáveis no Netlify

No Netlify, abra o site → **Project configuration** → **Environment variables**. Cadastre exatamente:

| Nome | Valor |
|---|---|
| `SUPABASE_URL` | URL do projeto, no formato `https://SEU-PROJETO.supabase.co` |
| `SUPABASE_PUBLISHABLE_KEY` | Chave pública `sb_publishable_...` do projeto (ou a chave anon legada, se o projeto ainda usar essa) |
| `SUPPORT_EMAIL` | E-mail de suporte exibido no sistema |

Aplique as variáveis ao contexto de **Builds**. Depois salve e faça **Clear cache and deploy site** (ou um novo deploy com cache limpo).

**Nunca** coloque `service_role`, `secret key`, senha do banco ou token privado no frontend, no GitHub ou em variáveis `VITE_`/públicas. O navegador deve usar somente a chave publicável/anon.

## 4. Teste controlado depois do deploy

Use uma conta de teste autorizada e faça, nesta ordem:

1. Login e logout.
2. Cadastro de uma categoria de teste.
3. Cadastro de um produto de teste associado à categoria.
4. Atualização do produto e recarga da página para confirmar persistência.
5. Registro de entrada e depois saída, conferindo o saldo.
6. Cadastro, edição e exclusão de um fornecedor e de um cliente de teste.
7. Verificação de alertas, relatórios e exportações.
8. Login com um usuário de cada perfil para verificar permissões.
9. Remoção dos registros de teste ao final.

Não use dados reais de clientes para validar o sistema.

## 5. Desenvolvimento local

1. Faça uma cópia de `.env.example` com o nome `.env.local`.
2. Preencha `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY` e `SUPPORT_EMAIL` com os valores do seu projeto.
3. Execute `npm run build` e depois `npm run dev`.
4. Acesse `http://localhost:4173`.

O arquivo `.env.local` é ignorado pelo Git e não deve ser enviado ao repositório.
