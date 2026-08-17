# Minhas Finanças

PWA de finanças pessoais com autenticação, dados individuais, foto de perfil, lançamentos fixos, orçamentos e reserva de emergência configurável.

## Configurar o Supabase

1. Crie um projeto no Supabase.
2. Abra **SQL Editor** e execute todo o arquivo `supabase.sql`.
3. Em **Project Settings → API**, copie a URL do projeto e a chave pública `anon`.
4. Preencha esses dois valores em `config.js`.
5. Em **Authentication → URL Configuration**, cadastre a URL publicada do aplicativo.

O banco usa Row Level Security: cada usuário acessa somente seus próprios lançamentos, limites, meta e perfil. As fotos são armazenadas no bucket `avatars`.

Sem as chaves do Supabase, o aplicativo oferece um modo local para testes. Nesse modo, os dados continuam apenas no navegador.

## Funcionalidades

- Cadastro e login por e-mail e senha
- Perfil com nome e foto de até 2 MB
- Ganhos e gastos comuns ou fixos mensais
- Consulta por mês com totais de ganhos, gastos e saldo
- Previsão dos próximos quatro meses baseada nas contas fixas
- Evolução real do saldo nos últimos seis meses
- Saldo negativo destacado em vermelho
- Cores distintas por categoria no gráfico
- Limites mensais editáveis por categoria
- Reserva de emergência com meta definida pelo usuário

## Publicação

O projeto é estático e pode ser publicado no GitHub Pages. Envie todos os arquivos para a raiz do repositório e ative **Settings → Pages → Deploy from a branch**.
