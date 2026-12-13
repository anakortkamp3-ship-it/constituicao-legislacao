# Constituição e Legislação — portal normativo do PJ

Portal de roleplay com Constituição e Legislação institucional. A Legislação contém 100 artigos fictícios, distribuídos em 10 títulos.

## Recursos
- Consulta pública à Constituição e aos 100 artigos da Legislação.
- Pesquisa por número, título, capítulo ou palavra-chave.
- Página individual para leitura integral de cada artigo.
- Painel administrativo protegido por login para cadastrar e editar artigos.
- Banco SQLite local.

## Instalação
1. Instale Node.js 18 ou superior.
2. Extraia o ZIP e abra a pasta no terminal.
3. Execute `npm install`.
4. Copie `.env.example` para `.env`.
5. Altere `SESSION_SECRET`, `ADMIN_USERNAME` e `ADMIN_PASSWORD`.
6. Execute `npm start` e acesse `http://localhost:3000`.
7. Área administrativa: `http://localhost:3000/admin/login`.

## Segurança antes de publicar
Este é um protótipo inicial. Antes de disponibilizar publicamente, implemente proteção CSRF, limitação de tentativas de login, backups, HTTPS, política de privacidade e revisão de segurança. Não publique dados pessoais ou informações sigilosas.

O conteúdo é fictício e não representa legislação brasileira nem órgão público real.
