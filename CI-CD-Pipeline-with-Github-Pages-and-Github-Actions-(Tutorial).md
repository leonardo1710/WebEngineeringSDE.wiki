# Build a CI/CD Pipeline with Github Pages and Github Actions

## Prerequisites
* Project Setup with npm and Webpack (see [Web Application Setup (NPM and Webpack)](https://github.com/leonardo1710/WebEngineeringSDE/wiki/Web-Application-Setup-(NPM-and-Webpack)))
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

![githubactions_first_page](https://user-images.githubusercontent.com/58170984/186446094-47752f7b-924d-4803-ba56-8c80f41b058a.PNG)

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
    - uses: actions/checkout@v3 # checkout your repo - this is an official action provided by GitHub
      with:
        persist-credentials: false # otherwise, the token used is the GITHUB_TOKEN, instead of your personal access token.
        fetch-depth: 0 # otherwise, there would be errors pushing refs to the destination repository.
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

![start_commit_github_actions](https://user-images.githubusercontent.com/58170984/186445879-da88ac22-6ed4-4c3c-844c-7ffe4affe079.PNG)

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

![github_actions_workflowscreen](https://user-images.githubusercontent.com/58170984/186445733-72e84c5b-1206-4334-b02a-537feb20e1c6.PNG)

If you select the workflow and click on `build`, you can see the detailed build process. In our case you should find the name of our step called "Run a multi-line script" which prints the echo message and a list of our repository files (this is because we first checked out the github repository on the ubuntu machine).

![github_actions_workflow_detail](https://user-images.githubusercontent.com/58170984/186445798-5a21951b-306d-4307-87c1-f188a87929ff.PNG)

## Adapt the Workflow to build your application
In the next step, we will update the workflow to run our npm/Webpack build process in an automate manner on our ubuntu machine. In the case of our application, the first step is to run the `npm run build` command. In order to run npm commands, `Node.js` must be installed on the instance. To do this, we use another official GitHub action, `setup-node-action`. For that delete the `echo` and `ls` commands and add the following:

```yml
name: Deploy to GitHub Pages

on:
  push: 
    branches: [ release ] # is triggered if push event in release branch occurs

jobs:
  build:
    runs-on: ubuntu-latest # run ubuntu

    steps:
    - uses: actions/checkout@v3 # checkout your repo - this is an official action provided by GitHub
      with:
        persist-credentials: false # otherwise, the token used is the GITHUB_TOKEN, instead of your personal access token.
        fetch-depth: 0 # otherwise, there would be errors pushing refs to the destination repository.
    - name: Build the application
      uses: actions/setup-node@v1
      with:
        node-version: '12.x'
    - run: npm i # install dependencies; eg node_modules
    - run: npm install eslint -g -D
    - run: eslint --init
    - run: npm run build # run build
```

Afterwards commit your changes again and push to the release branch to check if everything is working. This step will take a little bit longer than the previous workflow, since we are installing all dependencies and building the whole application.

> Note: if you face an ESLint configuration not found error, you are probably gitignoring the .eslintrc. Make sure to remove it from your .gitignore file.

All we need to do now is push the generated `/dist` folder to the publishing directory of our GitHub Pages site. In a manual setup, you would do this by changing to the folder where the files were generated. This would eventually be initialized as a new Git repository and the contained files would be pushed into the publishing directory (gh-pages). This is exactly what we will do automatically:

``` yml
name: Deploy to GitHub Pages

on:
  push: 
    branches: [ release ] # is triggered if push event in release branch occurs

jobs:
  build:
    runs-on: ubuntu-latest # run ubuntu

    steps:
    - uses: actions/checkout@v3 # checkout your repo - this is an official action provided by GitHub
      with:
        persist-credentials: false # otherwise, the token used is the GITHUB_TOKEN, instead of your personal access token.
        fetch-depth: 0 # otherwise, there would be errors pushing refs to the destination repository.
    - name: Build the application
      uses: actions/setup-node@v1
      with:
        node-version: '12.x'
    - run: npm i # install dependencies; eg node_modules
    - run: npm install eslint -g -D
    - run: eslint --init
    - run: npm run build # run build
    - name: Init new repo in dist folder and commit generated files
      run: |
        cd dist
        git init
        git add -A
        git config --local user.email "action@github.com"
        git config --local user.name "GitHub Action"
        git commit -m 'deploy'
    - name: Force push to destination branch
      uses: ad-m/github-push-action@master
      with:
        # Token for the repo. Can be passed in using $\{{ secrets.GITHUB_TOKEN }}
        github_token: ${{ secrets.GITHUB_TOKEN }}
        # Destination branch to push changes
        branch: gh-pages
        # Use force push to fully overwrite the destination branch
        force: true
        # We have to push from the folder where files were generated.
        # Same were the new repo was initialized in the previous step
        directory: dist
```
Again, after changing the `main.yml` file commit and push your changes to trigger the workflow.
If you take a look into your Github repository, you should be able to see the workflow under the actions on the one hand, and on the other hand you should find a branch `gh-pages` under your branches. This branch was created with the help of the script. This branch contains only the contents of the `dist` folder:
![image](https://user-images.githubusercontent.com/58170984/186445496-17ba5022-a44a-433c-8641-2bd52e49ccba.png)

## Activate Github Pages
Now that we configured the workflow successfully we must activate Github Pages. Therefore, navigate under `Settings` -> `Pages` and select the `gh-pages` branch as a source.

![activate_ghpages](https://user-images.githubusercontent.com/58170984/186445163-7886196d-31f6-4c8f-adf0-9ac3f39266fc.PNG)

The deployment of the page might take a few minutes. When GitHub Pages is done deploying, it should say "Your site is published at https://username.github.io/app-name/". Click on the link to see the result:

![image](https://user-images.githubusercontent.com/58170984/186445010-bdc4afe5-aa61-4284-a17c-7f302e2eaaf4.png)

Nice, the CI/CD pipeline is ready. From now on, the page will be redeployed automatically whenever it is pushed to the release branch.

## Resources