# Bora · portal de viagens

Portal de viagens feito com **Next.js (App Router)**, **React**, **TypeScript** e **CSS Modules**. Apresenta quatro destinos brasileiros, cada um com página própria: Rio de Janeiro, Salvador, Foz do Iguaçu e Ouro Preto.

Exercício do curso da EBAC sobre Next.js e componentização.

## Funcionalidades

- Página inicial com apresentação e acesso aos destinos.
- Lista de destinos em cards reutilizáveis.
- Página de cada destino em rota dinâmica (`/destinos/[id]`).
- Página de "não encontrado" para destinos que não existem.
- Menu que marca a seção atual.
- Layout responsivo, foco visível no teclado e link "Pular para o conteúdo".

## Decisões técnicas

- As páginas dos destinos são geradas no build com `generateStaticParams`.
- Um destino inexistente chama `notFound()`.
- Só o `Menu` é Client Component (`use client`), porque precisa de `usePathname` para saber a página atual. O resto roda no servidor.
- Cada componente tem o próprio `.module.css`. O CSS global guarda só o básico e os estilos de acessibilidade.

## Tecnologias

- Next.js 16 (App Router), React 19 e TypeScript
- CSS Modules
- ESLint

## Como rodar

Requisitos: Node.js 20.9 ou superior e npm.

```bash
npm ci
npm run dev
```

Abra http://localhost:3000.

| Comando | O que faz |
|---|---|
| `npm run lint` | Valida o código com ESLint |
| `npm run build` | Gera a versão de produção |
| `npm start` | Roda a versão de produção |

## Estrutura

```text
src/
  app/
    page.tsx               # página inicial
    destinos/page.tsx      # lista de destinos
    destinos/[id]/page.tsx # página de cada destino
    not-found.tsx          # página de não encontrado
  components/              # Layout, Menu e CardDestino
  data/destinos.ts         # dados dos destinos
  types/destino.ts         # tipo Destino
  styles/                  # estilos globais e da página
public/images/             # fotos dos destinos
```

## Créditos das imagens

As fotos são do Wikimedia Commons e mantêm suas licenças originais. Autores e licenças estão em [CREDITOS-IMAGENS.md](CREDITOS-IMAGENS.md).

## Autor

Feito por **Lucas de Oliveira**, desenvolvedor back-end Python.

[ilucasoliveira.dev](https://ilucasoliveira.dev) · [LinkedIn](https://www.linkedin.com/in/ilucasoliveira/) · [GitHub](https://github.com/ilucasoliveira)
