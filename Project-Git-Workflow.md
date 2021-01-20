# Project Git Workflow

## Branch Naming Convention
To contribute to this project, please ensure that you are working out of your own specific branch.

`git checkout -b dev/<YOURNAME>`

Please do not push your code to the 'main' or 'develop' branch as they are protected. Instead, push directly to your branch then open a pull request to merge your branch into the develop branch.

`git push origin dev/<YOURNAME>`

## Commit Messages
Please ensure that your commit messages are as descriptive as possible. If your code addresses a specific open issue, make sure to add "fixes" or "closes" followed by # then the issue number.

`git commit -m "adds additional validation to the getUserNameById method in service layer, closes #2"`

## Pull Requests
After pushing your code to your branch, head over to the repository and click on the "Pull Request" tab. When creating a Pull Request, you can add reviewers whom you would like to review your code. **_All pull requests require at least one code reviewer_**. 

If your code addresses a specific open issue and you forgot to specify the issue number, you can add that in the description of the Pull Request.

## Open Issues
When opening new issues, it's imperative to be as specific as possible.

Always include the following:
- Exact error message
- Description of what you did when the error arose
- File location/layer of the error (best guess)
Optional but recommended:
- Screenshot of error

## Development Branch
The development branch is the last line of defense before the main (production) branch and will be the branch that contains code that is generally tested. Code will move from the development branch to the main branch after sufficient integration and end-to-end testing.