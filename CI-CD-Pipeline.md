Build a CI/CD Pipeline for your Frontend App with Github Actions and Netlify.

# Intro

## What is Continuous Integration (CI)?
Continuous Integration is the process of continuously integrating code (eg. new features, bug fixes) in your project's source code. This is especially useful if you are working on an application in a team. Instead of waiting until all code is written and merging it at once (which could lead to a considerable amount of time spend for debugging, fixing not fitting sections of code and so on), CI provides a way for the development team to continuously commit small junks of code into the codebase. After committing code, it is checked whether the solution builds and passes tests or if some part of the code breaks the application and needs to be refactored.

### Essential Steps and Rules for good CI:
* VCS (Version Control System) is necessary
* Commit early and often: small junks of code make it easier to find potential bugs and how to fix them
* Build your solution on every commit: instead of building manually, the solution is automaticall built by a CI-Server with the latest changes  
* Automate tests: to get fast feedback, it is possible to run tests after each build automatically

## What is Continuous Delivery/Deployment (CD)?
The process of Continuous Deployment builds upon a Continuous Integration pipeline: it can only be established if there is an existing build and test automation. Continuous Deployment automates the process of releasing a build to your production server (eg. to your customers). If a change in the source code builds successfully (CI) it is automatically deployed to your production environment. This speeds up the release process and reduces the risk of errors and makes your application more stable and reliable.

# Build a CI/CD Pipeline for your Frontend App with Github Actions and Netlify

## Prerequisites
* Project Setup with npm and Webpack [See "How To"](https://github.com/leonardo1710/WebEngineeringSDE/tree/main/2WebDeveloperToolchain)
* Create a new Project Repository on Github (with your project setup)
* Create an Account on [Netlify](https://www.netlify.com/)

## What is Netlify?
Netlify is an all-in-one platform for automating modern web projects. Replace your hosting infrastructure, continuous integration, and deployment pipeline with a single workflow ([Netlify Docs](https://docs.netlify.com/)). In short, Netlify will help you to deploy your application easily by:
* Connecting your repository to Netlify
* Configuring your application build settings
* Deploying your application

## What is Github Actions?
With [Github Actions](https://docs.github.com/en/actions) you can automate processes (build, test and deployment) of your project directly from Github. These processes can be triggered from certain events like pushing of code, new releases and so on.

## Why Netlify and Github Actions?
As you may noticed, Netlify already provides an autodeploy out of the box, but for this small tutorial we will use Github Actions and Netlify together, because Netlify automatically builds and deploys your app on each push of source code (when built successful). In our case we do not want to deploy every push, but only changes made to a specific branch (like master branch). Furthermore, Github Actions includes 2000 free minutes per month for private repositories and unlimited minutes for public repositories (2021). 

## Configuration of Netlify for Deployment with Github Actions
Firstly, head to [Netlify](https://www.netlify.com/) and sign in and create a **New site from Git** on your personal dashboard. Choose Github and authorize Netlify to use Github. In a next step select your Github repository and give access to netlify (see image below).

![Authorize Netlify](https://github.com/leonardo1710/WebEngineeringSDE/blob/main/2WebDeveloperToolchain/images/authorize_netlify.PNG)

Afterwards, you have to set some build settings for your project. Select your main (or master) branch in `Branch to deploy`. You can leave out the field `Base directory` - if you have no subrepositories (eg. some directories you would not like to deploy). Define the `Build command` with the command from your npm build script (typically `npm run build`) and name your distribution directory as such (eg. `/dist`). You can see the settings from my npm/webpack Tutorial project in the image below.

![Main Netlify Settings](https://github.com/leonardo1710/WebEngineeringSDE/blob/main/2WebDeveloperToolchain/images/netlify_main_settings.PNG)




