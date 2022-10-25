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

# [Heroku Hack](https://www.developer-tech.com/news/2022/apr/19/github-notifies-victims-of-oauth-token-theft/)
On April 12th, GitHub uncovered signs that a malicious party had stolen OAuth user tokens. Heroku utilized OAuth tokens to provide a bridge to send code directly from Github to Heroku. This hack forced Heroku to revoke all tokens and sever the connection from Heroku applications and Github repositories in an attempt to stop hackers from accessing private repo data.
This directly impacted our teams ability to create review apps and utilize Heroku's pipeline for CI/CD.
### Our work around
We chose to use Heroku CLI and Git to push changes to our application. This required a bit of wiggling and copying code.
1. Clone the repo from Heroku to your local device. Make edits and push code up to Heroku using Git.
1. Review the staging app then promote to production.
1. Copy and replace files in github directory
1. Push code to repo, create pull request, review, approve, merge

# Azure Deployment
We started off our project utilizing Azure as our deployment option. We did in Heroku in under an hour what we spent a week trying to replicate in Azure. I even read (most of) a book on Azure app development. Our overall review: Azure is better for larger businesses needing flexible services with the capital to back their decisions. Even though we received $250 free student credits, we quickly ran through that. Luckily, we ran into this problem with enough time to pivot, but our suggestion is to keep it FREE when possible. Azure has a steeper learning curve and requires some networking skills. Heroku abstracts a lot of the networking setup away from the user, allowing for less flexibility but a quicker spin up.