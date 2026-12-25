# Lorem Ipsum Generator

A placeholder text generator with themed word lists: Cupcake, Tech, Space, Churrasco, Culinary and Chinese.

Live: <https://lorem-ipsum-scheir.vercel.app>

- Choose the number of paragraphs and their length: uniform, random or per paragraph.
- Set how complex the sentences are, from 1 to 4.
- See the word and paragraph count, and copy the text in one click.
- Light and dark theme.

Built with Next.js 16, React 19, TypeScript, Tailwind CSS 4 and Radix UI.

## Run

Needs Node.js 20.9 or newer and [pnpm](https://pnpm.io).

```bash
pnpm install
pnpm dev      # http://localhost:3000
pnpm build    # production build
pnpm start    # serve the build
```

There are no environment variables and no tests.

## Structure

```
app/                         Page, layout, global styles
components/                  The generator and its controls (ui/ holds shadcn components)
constants/ipsum-types.ts     The word lists
lib/generate-sentence.ts     Builds the sentences
types.ts                     Shared types
```

To add a theme, add a word list to `constants/ipsum-types.ts`.

## License

MIT, see [LICENSE.md](LICENSE.md).
