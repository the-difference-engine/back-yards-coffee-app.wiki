## Example workflow:

* Start at the local repo's default branch. Our default development branch is `qa`:

> `git checkout qa`

* Make sure you have the latest changes:

> `git pull origin qa`

* Start work on a new feature by creating a new branch:

> `git checkout -b <branch-name>`

* Stage and commit changes.

> `git add --all`

> `git commit -m "descriptive message"`

* Push the branch to the remote repository.

> `git push origin <branch-name>`

* On github, open a pull request comparing `<branch-name>` against the default `qa` branch.

_Read more about git flow [here](https://guides.github.com/introduction/flow/)._