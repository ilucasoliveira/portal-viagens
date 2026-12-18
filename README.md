# Bora · travel portal

A travel portal built with **Next.js (App Router)**, **React**, **TypeScript** and **CSS Modules**. It presents four Brazilian destinations, each with its own page: Rio de Janeiro, Salvador, Foz do Iguaçu and Ouro Preto.

Built as an exercise for the EBAC course module on Next.js and component design. The site's content is in Portuguese.

## Features

- Home page with an introduction and links to the destinations.
- Destination list made of reusable cards.
- One page per destination on a dynamic route (`/destinos/[id]`).
- "Not found" page for destinations that don't exist.
- Menu that highlights the current section.
- Responsive layout, visible keyboard focus and a "Skip to content" link.

## Technical decisions

- Destination pages are generated at build time with `generateStaticParams`.
- An unknown destination calls `notFound()`.
- Only the `Menu` is a Client Component (`use client`), because it needs `usePathname` to know the current page. Everything else runs on the server.
- Each component has its own `.module.css`. The global CSS only holds the basics and the accessibility styles.

## Tech stack

- Next.js 16 (App Router), React 19 and TypeScript
- CSS Modules
- ESLint

## Getting started

Requirements: Node.js 20.9 or newer and npm.

```bash
npm ci
npm run dev
```

Open http://localhost:3000.

| Command | What it does |
|---|---|
| `npm run lint` | Checks the code with ESLint |
| `npm run build` | Builds the production version |
| `npm start` | Runs the production version |

## Project structure

```text
src/
  app/
    page.tsx               # home page
    destinos/page.tsx      # destination list
    destinos/[id]/page.tsx # page for each destination
    not-found.tsx          # not found page
  components/              # Layout, Menu and CardDestino
  data/destinos.ts         # destination data
  types/destino.ts         # Destino type
  styles/                  # global and page styles
public/images/             # destination photos
```

## Image credits

The photos come from Wikimedia Commons and keep their original licenses. Authors and licenses are listed in [CREDITOS-IMAGENS.md](CREDITOS-IMAGENS.md).

## Author

Built by **Lucas de Oliveira**, Python back-end developer.

[ilucasoliveira.dev](https://ilucasoliveira.dev/en/) · [LinkedIn](https://www.linkedin.com/in/ilucasoliveira/) · [GitHub](https://github.com/ilucasoliveira)
