# Estúdio Bela

**Web platform for beauty studios.** It brings together the studio's public website, client sign-up and login, and authenticated areas for clients, professionals and administrators.

[Versão em português](README.md)

![Estúdio Bela: home page on desktop and mobile, with the headline "Beleza que expressa sua identidade." (Beauty that expresses your identity.)](images/cover.webp)

## About the product

I built Estúdio Bela to bring a beauty studio's online presence and client care together in a single system. Each role sees only what it needs:

- **clients** sign up, access their own area and browse the services;
- **professionals** view and register clients;
- **administrators** maintain the service catalog and access the management areas.

> **This repository contains only the compiled artifacts and files required to run the public Estúdio Bela demo. The complete application source code, including the frontend and API, is maintained in a private repository and is not available in this repository.**

## Screens

| Home page | Sign-in | Admin dashboard |
|---|---|---|
| ![Home page with menu, the headline "Beleza que expressa sua identidade.", the "Agendar horário" and "Conheça o time" buttons and the studio highlights section](images/screenshot-home.webp) | ![Sign-in screen with email and password fields, the "Esqueceu sua senha?" link and a panel with the brand's B symbol](images/screenshot-login.webp) | ![Admin dashboard with a side menu and shortcuts to the professionals' schedule, services, professionals, stock, financial report and booking](images/screenshot-dashboard.webp) |

The interface is in Brazilian Portuguese.

## Features

Working end to end, with the API and the database:

- **Public website** with home, services, team, about and contact sections.
- **Sign-up and sign-in** with email and password. Public sign-up always creates a client account.
- **Secure session:** a token valid for 30 minutes, kept only in the browser tab and revoked on sign-out.
- **Password recovery** through a single-use link valid for 30 minutes.
- **Role-based access control** (administrator, professional and client), checked by the API on every request.
- **Clients:** listing and registration for the staff, with tax ID (CPF) and phone masked.
- **Service catalog** with price and duration, available to every role and maintained by administrators.
- **Accessibility:** an adjustments menu (text size, contrast, grayscale, underlined links and the OpenDyslexic font), a skip link, visible focus and Brazilian Sign Language translation through VLibras.

Working only in the interface, with demo data labeled on screen: booking, the professionals' schedule, professional registration, stock, notices, the financial report (with CSV and PDF export) and the client home.

## Visual identity: Bela Signature

*Beleza que expressa sua identidade.* (Beauty that expresses your identity.)

| Color | Use |
|---|---|
| Cobalt blue `#2857EC` | Actions and navigation |
| Coral orange `#FF6647` | Highlights, always with graphite text |
| Warm neutral `#F3EFE6` | Page background |
| Graphite `#1C1E25` | Text, menu and dark panels |

Headings in Montserrat and body text in Inter. Text and background pairs follow the WCAG 2.x minimum contrast for level AA.

## Technologies

| Layer | Technologies |
|---|---|
| Interface | React 18, TypeScript, Material UI, React Router, React Hook Form |
| API | Python, FastAPI, SQLAlchemy, Pydantic, PyJWT, bcrypt |
| Database | PostgreSQL |
| Tests | Jest and Testing Library for the interface, Pytest for the API |

## Architecture

![Architecture diagram: React interface, FastAPI API and PostgreSQL, connected by HTTP with JSON and by SQLAlchemy, and the six-step authenticated request, from sign-in to role-based authorization](images/architecture.webp)

The interface is a single-page application that calls the API over HTTP with JSON and sends the token in the `Authorization` header. The API validates the token, reads the user's role from the database and only then serves the request.

## About the demo

- The management screens listed above use fictitious data and do not store information.
- The password-recovery email depends on an SMTP server configured in the demo environment.
- Do not use real personal data (tax ID, phone, email) when testing.
- The published version and its source revision are recorded in [`PUBLISHED_FROM.json`](PUBLISHED_FROM.json).

## Authorship

Built and maintained by Luciana Pereira ([@luciana-pereira](https://github.com/luciana-pereira)).

Third-party components distributed with the interface are listed in [NOTICES.md](NOTICES.md).
