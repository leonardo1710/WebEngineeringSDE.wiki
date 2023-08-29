# Setup a Vanilla TS Application with NPM and Vite

## Prerequisites
* Download and installation of [Node.js](https://nodejs.org/en/docs) (v.18.16 or later)
* Download and install a IDE of your choice (e.g. [VSCode](https://code.visualstudio.com/download))

## Setup
Inside your prefered working directory:

```
npm create vite@latest
```

Afterwards select `Vanilla` and `TS`. This will create a base template for you containing a `package.json` file, an `index.html` as an entry point and some `.ts` and `.css` files.

Don't forget to install the dependencies first before you run the project:

```
npm i
npm run dev
```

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

During development you can simply navigate to `/src/about/`, since Vite development mode works like a normal static file server. So if you want to add a link from your main `index.html` to your `about/index.html` file:

``` /index.html
... 
<body>
    <a href="/src/about/">About</a>
    <div id="app"></div>
    <script type="module" src="/src/main.ts"></script>
  </body>
```

During **build** you need to declare those `.html` files as entry points, otherwise the files won't be bundled correctly. Before you go on, try running a **build**, which bundles your files inside a `/dist` folder:

```
npm run build
```
Checkout your `/dist` folder.

Afterwards run the following to get a preview of your production-ready application:

```
npm run preview
```

The navigation to your `about/index.html` page will not work.

To define other entry points to your app add a `vite.config.ts` file in your root repository with the following:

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

Now you might get an error in your IDE saying that `Cannot find module 'path' or its corresponding type declarations.`. This is because TypeScript needs typings for any module. To solve this problem, you need to install `@types/node` package, which contains all type definitions for Node.js:

```
 npm i @types/node -D
```

Now try and run the `build` and `preview` scripts again and don't forget to checkout your freshly created files inside `/dist` folder.



For more information visit [Vite Getting Started](https://vitejs.dev/guide/)

