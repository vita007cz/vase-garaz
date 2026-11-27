# Astro Starter Kit: Minimal

```sh
npm create astro@latest -- --template minimal
```

> 🧑‍🚀 **Seasoned astronaut?** Delete this file. Have fun!

## 🚀 Project Structure

Inside of your Astro project, you'll see the following folders and files:

```text
/
├── public/
├── src/
│   └── pages/
│       └── index.astro
└── package.json
```

Astro looks for `.astro` or `.md` files in the `src/pages/` directory. Each page is exposed as a route based on its file name.

There's nothing special about `src/components/`, but that's where we like to put any Astro/React/Vue/Svelte/Preact components.

Any static assets, like images, can be placed in the `public/` directory.


##Požadavky projektu
Sémantika a přístupnost HTML: Povinné <html lang="cs">, jako úplně první prvek v <body> tzv. skip link (<a class="skip-link" href="#main">), na stránce přesně jeden <main id="main">, mřížku karet zabalit jako seznam <ul><li> (ne jen hromadu <div>, aby čtečka oznámila počet položek) a nedávat prázdné odkazy typu „více“ bez kontextu nebo aria-label.   Vrstvy stylů (@layer) a čistota CSS: Na úplném začátku stylů deklarovat @layer reset, tokens, base, components, utilities;. Nepoužívat v CSS selektory #id, žádné inline style="" v HTML a žádné !important.   Přísná pravidla BEM: Elementy se nezanořují (.card__title, nikdy .card__header__title), modifikátor se píše vždy společně s blokem (class="card card--featured"), a stavy přepínané JavaScriptem nejsou modifikátory, ale třídy typu .is-open nebo .is-hidden.   Jednotky a typografie: Písmo a mezery vždy v rem (písmo v px je chyba kvůli zoomu v prohlížeči), pro výšku přes celou obrazovku 100svh místo 100vh, šířku souvislého textu omezit na max-width: 65ch, plynulé posouvání obalit do @media (prefers-reduced-motion: no-preference) a u clamp() vždy kombinovat rem + vw.   Grid vs. Flexbox a @container: Pro rozvržení stránky a mřížky kolekcí používat CSS Grid, pro zarovnání prvků v jedné ose uvnitř komponent Flexbox a mezery dělat přes gap místo marginů. U obhajoby se řeší rozdíl @media (ptá se na okno/stránku) vs. @container (ptá se na obal komponenty – obal musí mít container-type: inline-size, prvek se nemůže dotazovat sám sebe).   Třívrstvá interaktivita a dva světy JS: Pořadí je vždy HTML (<details>/<summary>, nativní validace formulářů) → CSS (:focus-visible, :user-invalid, :checked) → teprve pak JS (používat textContent místo innerHTML, hlásit změny filtru přes aria-live="polite" a přepínač tmavého režimu načíst synchronním skriptem v <head>, ať neproblikne motiv). V Astru je klíčové vědět, že frontmatter (---) běží při buildu v Node.js, zatímco <script> běží u uživatele v prohlížeči.   

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

## 👀 Want to learn more?

Feel free to check [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).
