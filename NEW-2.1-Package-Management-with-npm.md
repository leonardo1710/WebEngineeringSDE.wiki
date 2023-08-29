# 2.1 Package Management with npm

## Prerequisites
* Download and installation of [Node.js](https://nodejs.org/en/docs) (v.18.16 or later)
* Check the installed npm version (`npm -v`) - this tutorial is based on v 9.6.1
* Download and install a IDE of your choice (e.g. [VSCode](https://code.visualstudio.com/download))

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

> Note: You can publish packages (a project described by a package.json file) to the [NPM registry](https://docs.npmjs.com/cli/v6/using-npm/registry).