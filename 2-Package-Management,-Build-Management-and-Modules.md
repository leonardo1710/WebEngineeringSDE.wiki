# Prerequisites
* Download and installation of [Node.js](https://nodejs.org/en/docs) (v.18.16 or later)
* Check the installed npm version (`npm -v`) - this tutorial is based on v 9.6.1
* Download and install a IDE of your choice (e.g. [VSCode](https://code.visualstudio.com/download))

# 1. Package Management
## Why do we need Package Managers?
Package managers like [NPM](), [pNPM]() and [Yarn]() help to automate the following:
* Find and download packages needed in your application
* Find any known package vulnerabilities
* Install dependencies at the appropriate location
* Keep track of new updates for all your packages
* Upgrade each package whenever there is a new release
* Remove the packages you no longer need

## What is a Package?
A package is a directory (or project) that has a `package.json` file used to record information about it.

> Note: you can publish packages (a project described by a `package.json` file) to the [NPM registry](https://docs.npmjs.com/cli/v9/using-npm/registry).

## Setup a Project with NPM
To initialize a web project as NPM project comes with two benefits: 
* First, you can manage dependencies (node packages) of your project 
* Secondly, you can add `npm scripts` to start, test, or deploy your project in a later stage of your project's lifecycle.

To initialize a project with npm run the following command in a directory of your choice:

``` shell
npm init
```
Now you should have a `package.json` file insider your project directory.

### What is `package.json`?
`package.json` is a project's metadata file which stores information about a specific project.
The `package.json`
* makes it possible to publish your project to the NPM registry
* makes it easy for others to manage and install your package
* makes your package reproducible and shareable with other developers

### `package.json` Fields
`name`: the project's name (lowercase and single word)
`version`: current version number of the project (major.minor.patch format)
`description`: brief description of your project
`main`: indicates the project's entry point, for example `"main": "./src/index.js"`
`scripts`: defines the script commands you want to run at various times in your project's lifecycle.
`dependencies`: The "dependencies" field lists all the packages a project depends on in production.
`devDependencies`: The "devDependencies" field lists all the packages a project does not need in production—but requires for its local development and testing purposes.

## How to Install Packages
There are two possible ways of how to install packages:  **locally** or **globally**. 

### Local Package Installation
A locally installed package is one that you can use only in the project in which you've installed it. You do so by navigating to the **root** of your project with command line and **run an installation** command, eg.: `npm i package-name`.

Alternatively, if the package you are installing is for development and testing purposes only, it should be installed as a **development dependency**: 
`npm install package-name --save-dev`.

The commands above will cause NPM to download three items into your project's root directory: a `node_modules` folder, a `package.json` file, and a `package-lock.json` file. 

### Global Package Installation
A globally installed package is a package that you can use anywhere on your system.

To install a package globally, you can run in terminal (anywhere):
`npm install package-name -g`

### Local vs. Global Package Installation
In most cases it is better to install a package locally. A locally installed package gets installed in the directory where you executed the `npm install package-name` command. Specifically, you will find a project's locally installed packages in its `node_module` directory. In contrast, a globally installed package gets installed in a single location on your system. The exact location depends on your system's configuration.

With locally installed packages you can use different versions of the same package in multiple applications. In contrast, upgrading a globally installed package updates the package for all projects - which can cause maintenance nightmares if the upgrade breaks compatibility with other packages.

**Global Package Examples**: NPM, React Native CLI, Vue CLI
**Local Package Examples**: Axios, Webpack, Jest, MomentJS

## What is `node_modules` Folder?
The `node_modules` directory is the folder where NPM places all the packages it downloads locally for your project. So after either running `npm i` command with an existing `package.json` file or installing your first dependency with `npm i package-name` the `node_modules` folder gets created automatically.

## What is `package-lock.json`?
The `package-lock.json` file is a document NPM uses to record the exact version of all the packages you've installed locally to your project's node_modules directory. It makes an app 100% reproducible in the exact way you published it to the NPM registry. So, suppose a user clones your app and runs the `npm install` command. In such a case, `package-lock.json` ensures that the user downloads the exact version of the packages you used to develop the application.

> Note: NPM will update the packages recorded in the package-lock.json file whenever you run the npm update command.

## Automated Task Running with NPM Scripts
For automated task running, we can define development, test and production scripts inside our `package.json`. The so-called `npm scripts`. For example:
``` json
{ 
  "name": "my-project",
  ...
  "scripts": {
    "start": "node src/index.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
}
```
NPM scripts can then be run from inside your terminal. To run the script inside `start` you need to run `npm run start`. For the `test` script `npm run test` and so on. Every time you change the underlying scripts in the` package.json` file's npm scripts, you only need to type `npm run start` in the command line without the specifics of the underlying script.

## Exercise
* Initialize a new project using NPM
* Create an `index.js` file which runs some Javascript code
* Define a script inside your `package.json` which executes the `index.js` file
* Play around with dependencies and keep track of what is happening inside your `package.json`, e.g. install a dependency, use the dependency inside your `index.js`, use a specific version of that dependency, remove the dependency

# 2. Build Management and Module Bundling

## Bundling and Modules
A bundler serves as a developmental instrument merging multiple JavaScript code files into a singular one, primed for production and browser loading. One remarkable aspect of bundlers is their ability to construct a dependency graph while navigating through your initial code files. This signifies that starting from the designated entry point, the bundling tool effectively monitors the dependencies of your source files as well as any third-party dependencies they rely upon.

Without dependency management, project bundlers and/or native ES modules we would add Javascript files to our HTML like this:
``` html
<!DOCTYPE html>
<html>
  <head>
    ...
  </head>
  <body>
    <h1>Hello Webpack</h1>
    <script src="../src/index.js"></script>
<script src="../src/myscript2.js"></script>
<script src="../src/myscript3.js"></script>
  </body>
</html>
```
However, this may become a tedious task over time, because you have to keep track of what Javascript you link to your HTML file (if we have many dependencies, different source files, that depend on a specific order and so on). 

In 2015 ECMAScript 6 standardized a declarative syntax for JavaScript `import` and `export` values. However, browsers did not support ECMAScript modules natively yet. So bundlers like [Webpack](https://webpack.js.org/) and [Rollup](https://rollupjs.org/) produced JavaScript files without ECMAScript module syntax. Webpack uses its own mechanism for splitting code into chunks and loading them dynamically. Rollup relies on the module loader RequireJS to be present at runtime.

Bundlers will generate one JavaScript bundle from all your source code inside a given folde (e.g. `/src`), which will be automatically put into a production or `/dist` folder afterwards. Then, it can be used in our entry point HTML file the following way:
``` html
<h1>Hello Webpack</h1>
<!-- Instead of 
<script src="../src/index.js"></script>
<script src="../src/myscript2.js"></script>
<script src="../src/myscript3.js"></script>
...
-->
<script src="bundle.js"></script>
```

## Modules
Finally, in 2016 browsers started to support the new script types and therefore the `import` and `export` syntax can be used in most modern browsers. See [JS Modules Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules).

### Are Bundling Tools obsolete?
In simple web applications the usage of ES modules only is probably enough. But bundling tools come with a lot more features than JavaScript bundling, for example:
* optimize code (dead branches, unreachable and unused code)
* pre and post processing steps like minification, obfuscation, transpilation (SCSS/SASS, TypeScript, JSX)
* provide development tools like dev servers, proxies, hot module reloarding etc
* static asset management

## Bundling Approaches - Vite vs. Webpack
As applications have become more complex and larger, the amount of JavaScript code has also increased. This has led to performance issues with bundling tools like Webpack. The extended wait times for starting a development server and the slow feedback loops can significantly impact developer productivity and satisfaction. Vite tackles these problems by making use of the built-in support for ES modules in browsers and leveraging advancements in JavaScript tools written in languages that can be compiled to native code. This results in quicker development builds and hot module replacement, ultimately improving the overall development experience.

When starting a development server, a bundler-based build approach has to crawl and build your entire application before it can be served (see figure below).
![image](https://github.com/leonardo1710/WebEngineeringSDE/assets/58170984/5b13fac5-3cab-4c2e-b226-0a69cdcb19ca)
*Bundle based Development Server ([Source](https://refine.dev/blog/what-is-vite-vs-webpack/#vite-vs-webpack))*

Vite improves the development server start time by pre-bundling dependencies using [esbuild](https://esbuild.github.io/) which is written in Go and bundles dependencies 10-100x faster.

![image](https://github.com/leonardo1710/WebEngineeringSDE/assets/58170984/7a5d0877-2372-4072-97b8-15a7c146e379)
*Native ESM based Development Server ([Source](https://refine.dev/blog/what-is-vite-vs-webpack/#vite-vs-webpack))*

## Project Setup Tutorials
The following two tutorials describe how to setup a web application with proper build and dependency management, using either Webpack or Vite:
* [Web Application Setup with Vite](https://github.com/leonardo1710/WebEngineeringSDE/wiki/2.1-Vite-Web-Application-Setup)
* [Web Application Setup with Webpack](https://github.com/leonardo1710/WebEngineeringSDE/wiki/2.2-Webpack-Web-Application-Setup)



 
