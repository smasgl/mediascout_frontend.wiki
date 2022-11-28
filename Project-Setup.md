# Svelte Setup
> Svelte is a radical new approach to building user interfaces. Whereas traditional frameworks like React and Vue do the bulk of their work in the browser, Svelte shifts that work into a compile step that happens when we build our app.

> Used node Version: v16.17.0
## Vite Project
> Vite is a build tool that aims to provide a faster and leaner development experience for modern web projects.

```bash
npm init vite@latest
Project name: .
Select a framework: » Svelte
Select a variant: » TypeScript

npm install
```
## Tailwind Setup
> Tailwind is a utility-first CSS framework packed with classes that can be composed to build any design, directly in our markup.

The easiest way to setup tailwind with svelte is using the svelte-tailwind adder tool.
```bash
npx svelte-add@latest tailwindcss
npm install
```

## Prettier setup
> Prettier is an opinionated code formatter that supports a lot of different programming languages

> Prettier is very popular because it improves code readability and makes the coding style consistent for teams.

```bash
npm install -D prettier prettier-plugin-svelte
```

Create `.prettierrc` file and add the following rules:
```json
{
    "arrowParens": "avoid",
    "bracketSpacing": false,
    "singleQuote": true,
    "svelteSortOrder": "options-scripts-markup-styles",
    "trailingComma": "es5",
    "semi": false
}
```

Then add a prettier script to `package.json`
```json
"format": "prettier --write src/**/*.{css,html,js,svelte}"
```

## ESlint setup
> ESLint statically analyzes your code to quickly find problems. It is built into most text editors and you can run ESLint as part of your continuous integration pipeline.

```bash
npm install -D eslint eslint-plugin-import eslint-plugin-svelte3
```

Create `.eslintrc.cjs` file and add the following:
```cjs
module.exports = {
  parser: '@typescript-eslint/parser', // add the TypeScript parser
  plugins: [
    'svelte3',
    '@typescript-eslint' // add the TypeScript plugin
  ],
  overrides: [ // this stays the same
    {
      files: ['*.svelte'],
      processor: 'svelte3/svelte3'
    }
  ],
  rules: {
    // ...
  },
  settings: {
    'svelte3/typescript': () => require('typescript'), // pass the TypeScript package to the Svelte plugin
    // OR
    'svelte3/typescript': true, // load TypeScript as peer dependency
    // ...
  }
};
```

Then add a eslint script to `package.json`
```json
"lint": "eslint --fix --quiet src --ext .ts,.svelte",
```

## ESlint & Prettier Script
To run both tools with one command add the following script to `package.json`

```json
"prepare": "npm run format && npm run lint"
```