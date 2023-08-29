# Setup a Vanilla TS Application with NPM and Vite

## Prerequisites
* Download and installation of [Node.js](https://nodejs.org/en/docs) (v.18.16 or later)
* Download and install a IDE of your choice (e.g. [VSCode](https://code.visualstudio.com/download))

## Setup
Inside your prefered working directory:

```
npm create vite@latest
```

Afterwards select `Vanilla` and `TS`.

## Multipage
When using multiple `.html` files inside your application you need to add some configurations to your Vite project. Suppose you have the following project structure:

```
├── package.json
├── vite.config.ts
├── index.html
└── src
    ├── main.ts
    └── about
        └── index.html
```

During development you can simply navigate to `/src/about/`, since Vite development mode works like a normal static file server. 

During build you need to declare those `.html` files as entry points. To do so add a `vite.config.ts` file in your root repository with the following:

``` vite.config.ts 
import { resolve } from 'path'
import { defineConfig } from 'vite'

export default defineConfig({
  build: {
    rollupOptions: {
      input: {
        main: resolve(__dirname, 'index.html'),
        about: resolve(__dirname, 'src/about/index.html')
      },
    },
  },
})
```

Inside `index.html`:

``` index.html
...
<body>
  <a href="/src/about/">About</a>
</bod>
...
```

Don't forget to add `"types": ["node"]` to your `tsconfig.json` (see [here](https://www.typescriptlang.org/tsconfig#types)).




For more information visit [Vite Getting Started](https://vitejs.dev/guide/)

