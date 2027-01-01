# Estúdio Bela

**Plataforma web para estúdios de beleza.** Reúne o site público do estúdio, o cadastro e o login de clientes e áreas autenticadas para clientes, profissionais e administração.

[English version](README.en.md)

![Estúdio Bela: página inicial em computador e celular, com o título "Beleza que expressa sua identidade."](images/cover.webp)

## Sobre o produto

Desenvolvi o Estúdio Bela para concentrar, num único sistema, a presença on-line de um estúdio de beleza e o cuidado com quem é atendido. Cada perfil vê só o que lhe cabe:

- **clientes** se cadastram, entram na própria área e consultam os serviços;
- **profissionais** consultam e cadastram clientes;
- **administração** mantém o catálogo de serviços e acessa as áreas de gestão.

> **Este repositório contém exclusivamente os artefatos compilados e os arquivos necessários para executar a demonstração pública do Estúdio Bela. O código-fonte completo da aplicação, incluindo a interface e a API, é mantido em um repositório privado e não está disponível neste repositório.**

## Telas

| Página inicial | Acesso | Painel administrativo |
|---|---|---|
| ![Página inicial com menu, chamada "Beleza que expressa sua identidade.", botões "Agendar horário" e "Conheça o time" e a seção de diferenciais do estúdio](images/screenshot-home.webp) | ![Tela de login com campos de e-mail e senha, link "Esqueceu sua senha?" e painel com o símbolo B da marca](images/screenshot-login.webp) | ![Painel administrativo com menu lateral e atalhos para agenda dos profissionais, serviços, profissionais, estoque, relatório financeiro e agendamento](images/screenshot-dashboard.webp) |

## Funcionalidades

Funcionam de ponta a ponta, com API e banco de dados:

- **Site público** com início, serviços, time, institucional e contato.
- **Cadastro e login** com e-mail e senha. O cadastro público sempre cria uma conta de cliente.
- **Sessão segura:** token com validade de 30 minutos, guardado só na aba do navegador e revogado no logout.
- **Recuperação de senha** por link de uso único válido por 30 minutos.
- **Controle de acesso por perfil** (administrador, profissional e cliente), conferido pela API em cada requisição.
- **Clientes:** listagem e cadastro para a equipe, com CPF e telefone mascarados.
- **Catálogo de serviços** com preço e duração, consultado por todos os perfis e mantido pela administração.
- **Acessibilidade:** menu de ajustes (tamanho do texto, contraste, escala de cinza, links sublinhados e fonte OpenDyslexic), link para pular ao conteúdo, foco visível e tradução para Libras pelo VLibras.

Funcionam só na interface, com dados de demonstração identificados na própria tela: agendamento, agenda dos profissionais, cadastro de profissionais, estoque, avisos, relatório financeiro (com exportação em CSV e PDF) e início do cliente.

## Identidade visual: Bela Signature

*Beleza que expressa sua identidade.*

| Cor | Uso |
|---|---|
| Azul cobalto `#2857EC` | Ação e navegação |
| Laranja coral `#FF6647` | Destaque, sempre com texto grafite |
| Neutro quente `#F3EFE6` | Fundo das páginas |
| Grafite `#1C1E25` | Texto, menu e painéis escuros |

Títulos em Montserrat e texto em Inter. Os pares de texto e fundo seguem os contrastes mínimos da WCAG 2.x para o nível AA.

## Tecnologias

| Camada | Tecnologias |
|---|---|
| Interface | React 18, TypeScript, Material UI, React Router, React Hook Form |
| API | Python, FastAPI, SQLAlchemy, Pydantic, PyJWT, bcrypt |
| Banco de dados | PostgreSQL |
| Testes | Jest e Testing Library na interface, Pytest na API |

## Arquitetura

![Diagrama da arquitetura: interface React, API FastAPI e PostgreSQL, ligados por HTTP com JSON e SQLAlchemy, e a sequência da requisição autenticada em seis passos, do login à autorização pelo perfil](images/architecture.webp)

A interface é uma aplicação de página única que chama a API por HTTP com JSON e envia o token no cabeçalho `Authorization`. A API valida o token, lê o perfil do usuário no banco e só então atende a requisição.

## Sobre a demonstração

- As telas de gestão listadas acima usam dados fictícios e não gravam informações.
- O envio do e-mail de recuperação de senha depende de um servidor SMTP configurado no ambiente da demonstração.
- Não use dados pessoais reais (CPF, telefone, e-mail) ao testar.
- A versão publicada e a revisão de origem estão registradas em [`PUBLISHED_FROM.json`](PUBLISHED_FROM.json).

## Autoria

Desenvolvido e mantido por Luciana Pereira ([@luciana-pereira](https://github.com/luciana-pereira)).

Componentes de terceiros distribuídos com a interface estão listados em [NOTICES.md](NOTICES.md).
