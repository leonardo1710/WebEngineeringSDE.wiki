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


## Integrate ESLint
[ESLint](https://eslint.org/) helps you to set up rules and to enforce code style across your code base.

Install ESLint:
```
npm install eslint eslint-plugin-import@latest --save-dev
```
Now we can define a configuration for ESLint. For that create a `.eslintrc` file in root directory of the project. 

``` json
// .eslintrc
{
  "env": {
    "browser": true,
    "node": true
  },
  "ignorePatterns": ["node_modules/", "dist/", ".eslintrc"],
  "settings": {
    // Tells eslint how to resolve imports
    "import/resolver": {
      "node": {
        "paths": ["srx"],
        "extensions": [".js", ".jsx", ".ts", ".tsx"],
      },
    },
  },
  "rules": {
    "no-console": "off",   // disable warnings when logging to console
    "linebreak-style": 0,  // disable LF and CRLF linebreak errors
    "no-plusplus": "off"   // disable no-plusplus errors
  }
}
```
Now you can define your own linting rules for your project ([ESLint rules](https://eslint.org/docs/rules/)). 
You can also define a sharable ESLint configuration, for example [Airbnb lint configuration](https://github.com/airbnb/javascript/tree/master/packages/eslint-config-airbnb) which is based on [Airbnb's Stye Guide](https://github.com/airbnb/javascript). 

To do so, you have to install it with npm:
``` shell
npx install-peerdeps --dev eslint-config-airbnb
```
And extend your `.eslintrc`:

```
// .eslintrc
{
  ...
  "rules": {
    ...
  }
  "extends": "airbnb",
}
```

To run the linter we must first add an npm script command inside `package.json` and tell ESLint which files to lint. Additionally, we can add the `npm run lint` command to our `npm run dev` to lint on each development start:

``` json
{
  "scripts": {
    "dev": "npm run lint && vite",
    "build": "vite build",
    "preview": "vite preview",
    "serve": "npm run build && vite preview",
    "lint": "eslint . --ext .js,.tsx"
  },
}

```

If you run `npm run lint` now, you will probably get several linting errors. Those are the enforced linting guidelines from airbnb which need to be fixed. If you like to disable some of them you can edit it in the `rules` section of your `.eslintrc` file. Though, it is better to follow the guidelines and fix them.

![image](https://user-images.githubusercontent.com/58170984/187927313-71c923bb-ab4a-4925-baf2-f448579d6318.png)

> Note: Most IDEs provide an ESLint Plugin, for example in VSCode you can install [ESLint Extension](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint). After installing ESLint you might have to restart the IDE to see Linting results.

## Use SASS
Sass is an extension (pre-processor) to CSS which will be converted to CSS during build time. Vite provides built-in support for `.scss`, `.sass`, `.less`, `.styl` and `.stylus` files. There is no need to install Vite-specific plugins for them, but the corresponding pre-processor itself must be installed, eg in case of SASS (see [CSS in Vite](https://vitejs.dev/guide/features.html#css-pre-processors)):

```
npm add -D sass
```

Now you can create a new stylesheet with your preferred syntax (eg. `.scss` or `.sass`) and use it out-of-the-box inside your JavaScript files:

``` css
/* styles.scss */
$body-color: red;

body {
  color: $body-color;
}
```

``` js
// main.js
import './src/styles/styles.scss';

// other js code ...
```

Result should look like this:

![image](https://user-images.githubusercontent.com/58170984/188427235-2d82ab4f-c683-4a6d-907b-6d07075e1d79.png)



For more information visit [Vite Getting Started](https://vitejs.dev/guide/)

