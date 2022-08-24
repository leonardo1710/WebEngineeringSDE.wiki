# What is Continuous Integration (CI)?
Continuous Integration is the process of continuously integrating code (eg. new features, bug fixes) in your project's source code. This is especially useful if you are working on an application in a team. Instead of waiting until all code is written and merging it at once (which could lead to a considerable amount of time spend for debugging, fixing not fitting sections of code and so on), CI provides a way for the development team to continuously commit small junks of code into the codebase. After committing code, it is checked whether the solution builds and passes tests or if some part of the code breaks the application and needs to be refactored.

## Essential Steps and Rules for good CI:
* VCS (Version Control System) is necessary
* Commit early and often: small junks of code make it easier to find potential bugs and how to fix them
* Build your solution on every commit: instead of building manually, the solution is automaticall built by a CI-Server with the latest changes  
* Automate tests: to get fast feedback, it is possible to run tests after each build automatically

# What is Continuous Delivery/Deployment (CD)?
The process of Continuous Deployment builds upon a Continuous Integration pipeline: it can only be established if there is an existing build and test automation. Continuous Deployment automates the process of releasing a build to your production server (eg. to your customers). If a change in the source code builds successfully (CI) it is automatically deployed to your production environment. This speeds up the release process and reduces the risk of errors and makes your application more stable and reliable.

# CI/CD Workflow
A typical CI/CD Workflow looks like the following:
![image](https://user-images.githubusercontent.com/58170984/186418953-cbb59587-f2b6-4011-a756-dd4590b01828.png)

# Important CI/CD Principles
* Modular design: The system should be structured to support iterative releases. Avoid tight coupling between components. Implement metrics that help identify problems in real-time.
* Test-driven development: practice test-driven development to keep code in a deployable state at all times. Comprehensive and robust automated test suite.
* Small Iterations: Always keep new features small enough to be implemented within a few days.
* Production-oriented staging: The development team can push code into production-like staging environments. This ensures that the new version of the software will work in the production environment.
* Instant deployment: anyone can deploy any version of the software to any environment on demand at the "push of a button".
* "You build it, you run it": All autonomous development teams should be responsible for the quality and stability of the software they build.

## When do I run CI/CD? 
> When every developer on the team can stop their work and move the current development version of the code into production within 20 minutes or less, without anyone worrying about what might happen. 

> Congratulations, in this case, CI/CD is successfully implemented!