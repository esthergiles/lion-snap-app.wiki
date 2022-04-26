# [CI/CD](https://www.redhat.com/en/topics/devops/what-is-ci-cd)
For a good portion of our project, we utilized Heroku pipelines integrated with our GitHub repo for continuous integration and delivery. This pipeline utilized 3 main containers in Heroku:
1. Review App(s)
1. Staging App
1. Production App

### Our development process...
1. Make changes on local device in branch associated with issue card
1. Push local code to main repo
1. Initiate a pull request
1. This pull request would trigger Heroku to automatically create a [review app](https://devcenter.heroku.com/articles/github-integration-review-apps).
    1. Review apps run the code in any GitHub pull request in a complete, disposable Heroku app. Review apps each have a unique URL you can share, making them a great way to propose, test, and merge changes to your code base. These apps can be configured to generate automatically.
1. Once the proposed code was reviewed and approved, the pull request could be merged and subsequent branches and issues closed.
1. This would trigger Heroku to automatically destroy the review app created and would trigger an automatic deployment off the new code to the staging app.
1. Once the staging app was reviewed and approved, the code could be promoted to production.


[Video of our process.](https://www.loom.com/share/a69c8e875ce64f1f8321d1c00428c479)

# Heroku Hack
# Azure Deployment
