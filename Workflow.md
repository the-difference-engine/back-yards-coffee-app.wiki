## Example git workflow:

* Start at the local repo's default branch. Our default development branch is `qa`:

> `git checkout qa`

* Make sure you have the latest changes:

> `git pull origin qa`

* Start work on a new feature by creating a new branch:

> `git checkout -b <your-branch-name>`

* Stage and commit changes.

> `git add --all`

> `git commit -m "descriptive message"`

* Testing before committing and pushing to GitHub. 

> go to Tools/RuboCop/RuboCop Check Single File
(once all errors fixed) 

> run `rspec` 
(if all tests pass proceed to push) 

* Push the branch to the remote repository.

> `git push origin <your-branch-name>`

## Make a Pull Request

* On github, open a pull request comparing `<your-branch-name>` against the default `qa` branch.  Please include a link to the trello card.

* Make a request for your PR to be reviewed. Merging will be locked until the PR has been reviewed and approved by a team member.

_Read more about git flow [here](https://guides.github.com/introduction/flow/)._