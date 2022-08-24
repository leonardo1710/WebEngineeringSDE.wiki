# Build a CI/CD Pipeline with Github Pages and Github Actions

## Prerequisites
* Project Setup with npm and Webpack [See "How To"](https://github.com/leonardo1710/WebEngineeringSDE/wiki/Web-Application-Setup-(NPM-and-Webpack))
* Create a new Project Repository on Github (with your project setup)

## What is GitHub Pages?
GitHub Pages is a static site hosting service that allows web pages to be deployed directly from a GitHub repository. There are three types of GitHub Pages sites: Project, User, and Organization sites. Project sites are associated with a specific project hosted on GitHub. User and organization sites are associated with a specific account on github.com.

In this exercise, we will use GitHub Pages as the deployment platform for the application, that is, for the GitHub repository you have created. The source files for a project site will be placed in the same repository that you created.

By default, GitHub Pages uses a branch called `gh-pages` as the deployment source.

### Limitations in GitHub Pages
* GitHub Pages must not exceed 1GB in size
* Bandwidth limit of 100GB per month
* 10 builds/hour

## Create a Github Action Workflow
A first step for building the application CI/CD pipeline is to create a GitHub Action. In your repository, select the `Actions` tab.

Here you can select preconfigured workflows (e.g. Deploy Node.js to Azure Web App, Deploy to Amazon ECS) or create your own workflow. Please select `set up a workflow yourself` here:

![Github Actions First Page]()

GitHub Actions now suggests a `main.yml` file. Take a close look at the file. As you can see, a workflow in GitHub Actions consists of:
* Workflows are defined in a YAML file located in the `.github/workflows` directory of your repo
* One or more events can trigger the workflow (e.g. on: push or on: pull_request)
* Each workflow has a number of jobs
* Each job starts on a new instance (e.g. Ubuntu-latest)
* Each job consists of several steps, in which single actions or bash commands are executed

For now, delete all contents of the main.yml file and insert the following configuration.

``` yml
name: Deploy to GitHub Pages

on:
  push: 
    branches: [ release ] # is triggered if push event in release branch occurs

jobs:
  build:
    runs-on: ubuntu-latest # run ubuntu

    steps:
    - uses: actions/checkout@v2 # checkout your repo - this is an official action provided by GitHub

    - name: Run a multi-line script
      run: |
        echo test the checkout action,
        ls -a
```