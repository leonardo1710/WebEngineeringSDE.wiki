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