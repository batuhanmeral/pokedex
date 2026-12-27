# Pokedex

A web encyclopedia of all 1025 Pokemon from the first nine generations, in Turkish and English. The data comes from [PokeAPI](https://pokeapi.co).

**[Open the live application](https://pokedex-batuhanmeral.vercel.app/tr)**

![Home page with the search field, type and generation filters and a grid of Pokemon cards](docs/pokedex.png)

## Features

- Search by name or number, and filter by type and generation.
- Detail pages with stats, abilities, type matchups, evolution chain, alternate forms, moves, encounter locations and the Pokemon's cry.
- Side-by-side comparison of two Pokemon.
- A team builder for up to six Pokemon that shows the team's weaknesses. A link shares the exact team.
- A button that opens a random Pokemon.
- Light and dark mode.

## Screenshots

![Charizard detail page with artwork, species info, base stats, type matchups and abilities](docs/pokemon.png)

![Team builder with six Pokemon and the team analysis panel](docs/team.png)

![Compare page with the base stats of Braixen and Kangaskhan side by side](docs/compare.png)

## Tech stack

| Category    | Technology                                                 |
| ----------- | ---------------------------------------------------------- |
| Framework   | [Next.js 16](https://nextjs.org) (App Router) and React 19 |
| Language    | [TypeScript](https://www.typescriptlang.org)               |
| Styling     | [Tailwind CSS 4](https://tailwindcss.com)                  |
| Data source | [PokeAPI](https://pokeapi.co)                              |
| Theming     | [next-themes](https://github.com/pacocoursey/next-themes)  |
| Tests       | [Vitest](https://vitest.dev)                               |
| Hosting     | [Vercel](https://vercel.com)                               |

## Getting started

Requires Node.js 22.12+, 24 or 26+. No API key, database or environment variable is needed.

```sh
npm install
npm run dev  # http://localhost:3000
```

## Tests and build

```sh
npm run check  # lint, type check and unit tests with coverage
npm test       # unit tests only
npm run build  # production build
```

To report a vulnerability, see [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE)
