# Doa Aqui

Aplicativo de doação de itens entre pessoas físicas, ONGs e instituições beneficentes.
Projeto acadêmico (Fatec) das disciplinas de Laboratório de Software e Desenvolvimento Mobile.

O Doa Aqui é um **aplicativo nativo em React Native** e usa o
**Supabase** como backend: autenticação, API de dados e banco PostgreSQL com regras de acesso (RLS).

## Estrutura do repositório

| Pasta | Conteúdo |
| --- | --- |
| `app/` | Aplicativo React Native (CLI), com os projetos nativos |
| `supabase/` | Migrações do banco PostgreSQL, políticas RLS, testes de autorização e contas de teste |

## Começar

```bash
cd app
npm install
npm run apresentar
```

Isso abre o emulador Android, instala o app e o abre. Requisitos, comandos de desenvolvimento e o mapa das
telas estão em [`app/README.md`](app/README.md). As contas de teste (administradora, doador e interessado)
estão em [`supabase/README.md`](supabase/README.md).

