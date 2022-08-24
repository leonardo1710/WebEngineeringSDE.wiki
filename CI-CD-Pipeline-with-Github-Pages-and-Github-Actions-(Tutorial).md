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

Next a commit must be made so that the yml file is in your repository. This can be done via the Github GUI by clicking `Start commit`. Here you only have to enter a commit message. 
What this yaml file does is the following: in the event of `push` on a branch called `release` do
* spawn an ubuntu machine with lates version
* checkout the repo 
* echo "test the checkout action" on the machine
* list all existing files and directories of the machine

![Commit main.yml]()

In order to have the new yml file locally in the `.github/workflows/` folder, you have to pull the change from the remote:
``` shell
git pull
```
## Create a Release Branch
Our goal is to deploy the web application each time we push to a branch called `Release`. For that, we must first create a branch and push it to our remote.

``` git bash
git branch release
git checkout release
git add .
git commit -m "test the workflow"
git push --set-upstream origin release
```

Now you should see in the GitHub repository under `Actions` that a new workflow has been triggered. If the workflow is currently executing, the status is indexed in yellow, if the workflow has finished executing, the status is green. If there were errors while executing the workflow, the status will be colored red:

![workflow page github actions]()

If you click the workflow and on `build` you can see a detailed build process. In our case you should find the name of our step called "Run a multi-line script" which prints the echo message and a list of our repository files (this is because we first checked out the github repository on the ubuntu machine).

![detailes workflow steps]()
