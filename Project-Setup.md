# Svelte Setup
> Svelte is a radical new approach to building user interfaces. Whereas traditional frameworks like React and Vue do the bulk of their work in the browser, Svelte shifts that work into a compile step that happens when we build our app.

> Used node Version: v16.17.0
## Initialization
### Vite Project
> Vite is a build tool that aims to provide a faster and leaner development experience for modern web projects.

```bash
npm init vite@latest
Project name: .
Select a framework: » Svelte
Select a variant: » TypeScript

npm install
```
### Tailwind Setup
> Tailwind is a utility-first CSS framework packed with classes that can be composed to build any design, directly in our markup.

The easiest way to setup tailwind with svelte is using the svelte-tailwind adder tool.
```bash
npx svelte-add@latest tailwindcss
npm install
```
Add the custom app colors (theme) to the tailwind.config.cjs file.
```cjs
  theme: {
    colors: {
      primary: "#212121",
      secondary: "#313131",
      background: "#101010",
      accent: "#53aedd",
      text: "#eeeeee"
    }
  }
```
