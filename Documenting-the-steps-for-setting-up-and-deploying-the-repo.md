1. Fork repo
2. Clone repo locally
  * setup `.gitignore`
  * run `npm install`
  * run `heroku local`
  * using nvm, change node engine specified in `package.json`
3. Setup branch protection rules on gomix
  * require status checks to pass before merging
  * require branches to be up to date before merging
  * require linear history
  * include administrators
4. Only allow rebase merging
5. Restrict pushing onto `gomix` and `master` using `git config branch.[default branch].pushRemote no_push`
6. Setup Heroku app and automated deployment
7. Setup GitHub Action
8. Setup Dockerfile
9. Setup Heroku.yml manifest
10. Install linters
11. Setup logger
12. Setup Prettier

To Do:
* setup VSCode debugger
