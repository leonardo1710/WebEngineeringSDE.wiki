# What is Github Actions?
With [Github Actions](https://docs.github.com/en/actions) you can automate processes (build, test and deployment) of your project directly from Github. These processes can be triggered from certain events like pushing of code, new releases and so on.

Github Actions are event-driven: you can specify commands that should run when certain events (eg. push to /main branch) occur. 

![event driven](https://docs.github.com/assets/images/help/images/overview-actions-simple.png)

## Components of Github Actions:
### Workflows
You can add so-called workflows to your Git repository. A workflow is an automated procedure that is made out of one or more [jobs](#jobs) and can be scheduled or triggered when [events](#events) occure.
#### <a name="events">Events</a>
Events can trigger workflows. For example, a push to a specific branch can trigger a workflow to deploy the application. Events can be customized in detail, eg. trigger workflow when a push is made and the commit was tagged with a specific label. To see a list of events and example configurations [click here](https://docs.github.com/en/actions/reference/events-that-trigger-workflows)
### <a name="jobs">Jobs</a>
A job is part of a workflow. Each job can have multiple steps that execute in the same [runner](#runner). A workflow with multiple jobs runs them in parallel by default. You can define sequential execution of jobs too, for example if a job depends on the outcome of another job. See examples [here](https://docs.github.com/en/actions/reference/workflow-syntax-for-github-actions#example-requiring-dependent-jobs-to-be-successful).
### <a name="actions">Actions</a>
Actions are the smallest building part of workflows. You can create your own actions or use predefined actions provided by the Github community.
### <a name="runner">Runner</a>
Runners are the servers on which the workflows run. Github provides some predefined runners that you can use. It is also possible to host your own runner. If you use runners from Github itself you can choose from different OS runners: Ubuntu Linux, Microsoft Windows or macOS.

![Example Event and Workflow in Github Actions](https://docs.github.com/assets/cb-33882/images/help/images/overview-actions-event.png)

## Resources
[Github Actions Documentation](https://docs.github.com/en/actions/learn-github-actions/understanding-github-actions)