# Task 3.4 -- Rebase for a Clean History

-   **Level:** Intermediate
-   **Real-time scenario:** Your feature branch is behind `main` and has
    messy commits. Clean it up before raising the pull request.

------------------------------------------------------------------------

## 1. Create a feature branch with three small commits, then add a new commit to main

### Create the feature branch

``` bash
git checkout -b feature/report
```

**Command breakdown:**

-   `git` --- executes Git.
-   `checkout` --- switches branches.
-   `-b` --- creates a new branch and switches to it.
-   `feature/report` --- the name of the new branch.
-   `git checkout -b feature/report` --- creates a separate branch named
    `feature/report` from the current branch and switches to it.

### Create the initial report draft

``` bash
echo 'Report: Initial draft' > report.txt
```

This command creates a new file named `report.txt` and writes the text
`Report: Initial draft` into it. If the file already contains content,
`>` overwrites that content.

``` bash
git add report.txt
```

**Command breakdown:**

-   `git` --- executes Git.
-   `add` --- stages the changes for the commit.
-   `report.txt` --- the file to be staged.
-   `git add report.txt` --- stages the `report.txt` file.

``` bash
git commit -m "Add initial report draft."
```

**Command breakdown:**

-   `git` --- executes Git.
-   `commit` --- saves the staged changes in Git history.
-   `-m` --- specifies the commit message.
-   `"Add initial report draft."` --- the message describing the
    changes.

This command creates the first commit on the `feature/report` branch.

**Screenshot -- First Feature Commit**

![Screenshot](screenshots/Task_3.4_Screenshot_01_First_Feature_Commit.png)

### Add the report status

``` bash
echo 'Report status: In progress' >> report.txt
```

This command appends `Report status: In progress` as a new line in
`report.txt`. The `>>` operator appends the text without overwriting the
existing content.

``` bash
git add report.txt
```

**Command breakdown:**

-   `git` --- executes Git.
-   `add` --- stages the changes for the commit.
-   `report.txt` --- the file to be staged.
-   `git add report.txt` --- stages the updated `report.txt` file.

``` bash
git commit -m "Add report status"
```

**Command breakdown:**

-   `git` --- executes Git.
-   `commit` --- saves the staged changes in Git history.
-   `-m` --- specifies the commit message.
-   `"Add report status"` --- the message describing the changes.

This command creates the second commit on the `feature/report` branch.

**Screenshot -- Second Feature Commit**

![Screenshot](screenshots/Task_3.4_Screenshot_02_Second_Feature_Commit.png)

### Add the report owner

``` bash
echo 'Report owner: DevOps team' >> report.txt
```

This command appends `Report owner: DevOps team` as a new line in
`report.txt`. It does not overwrite the existing content.

``` bash
git add report.txt
```

**Command breakdown:**

-   `git` --- executes Git.
-   `add` --- stages the changes for the commit.
-   `report.txt` --- the file to be staged.
-   `git add report.txt` --- stages the updated `report.txt` file.

``` bash
git commit -m "Add report owner"
```

**Command breakdown:**

-   `git` --- executes Git.
-   `commit` --- saves the staged changes in Git history.
-   `-m` --- specifies the commit message.
-   `"Add report owner"` --- the message describing the changes.

This command creates the third commit on the `feature/report` branch.

**Screenshot -- Third Feature Commit**

![Screenshot](screenshots/Task_3.4_Screenshot_03_Third_Feature_Commit.png)

### Switch to the main branch

``` bash
git checkout main
```

**Command breakdown:**

-   `git` --- executes Git.
-   `checkout` --- switches branches.
-   `main` --- the branch to which we want to switch.
-   `git checkout main` --- switches to the `main` branch.

### Add a new commit to main

``` bash
echo 'Main branch update' > main-update.txt
```

This command creates a new file named `main-update.txt` and writes the
text `Main branch update` into it. If the file already contains content,
`>` overwrites that content.

``` bash
git add main-update.txt
```

**Command breakdown:**

-   `git` --- executes Git.
-   `add` --- stages the change for the commit.
-   `main-update.txt` --- the file to be staged.
-   `git add main-update.txt` --- adds `main-update.txt` to the staging
    area.

``` bash
git commit -m "Update main branch"
```

**Command breakdown:**

-   `git` --- executes Git.
-   `commit` --- saves the staged changes in Git history.
-   `-m` --- specifies the commit message.
-   `"Update main branch"` --- the message describing the changes.

This command creates a new commit on the `main` branch.

**Screenshot -- Main Branch New Commit**

![Screenshot](screenshots/Task_3.4_Screenshot_04_Main_Branch_New_Commit.png)

------------------------------------------------------------------------

## 2. Rebase the feature on the latest main

### Switch to the feature branch

``` bash
git checkout feature/report
```

**Command breakdown:**

-   `git` --- executes Git.
-   `checkout` --- switches branches.
-   `feature/report` --- the branch to which we want to switch.
-   `git checkout feature/report` --- switches to the `feature/report`
    branch.

### Fetch the latest remote repository information

``` bash
git fetch origin
```

**Command breakdown:**

-   `git` --- executes Git.
-   `fetch` --- downloads the latest remote repository information
    without merging it into the current branch.
-   `origin` --- the name of the configured remote GitHub repository.
-   `git fetch origin` --- fetches the latest branch and commit
    information from GitHub.

### Rebase the feature branch

``` bash
git rebase main
```

**Command breakdown:**

-   `git` --- executes Git.
-   `rebase` --- reapplies feature branch commits on top of another
    branch.
-   `main` --- the branch containing the latest local commits.
-   `git rebase main` --- moves the three feature commits on top of the
    latest local `main` history.

**Screenshot -- Rebase Completed**

![Screenshot](screenshots/Task_3.4_Screenshot_05_Rebase_Completed.png)

------------------------------------------------------------------------

## 3. Squash the three commits into one using an interactive rebase

``` bash
git rebase -i HEAD~3
```

**Command breakdown:**

-   `git` --- executes Git.
-   `rebase` --- rewrites commit history.
-   `-i` --- opens interactive mode, allowing commits to be edited,
    reordered, or squashed.
-   `HEAD` --- refers to the current commit.
-   `~3` --- moves three commits back from the current commit.

This command opens the interactive rebase editor for the last three
commits. Keep `pick` for the first commit and change the next two `pick`
commands to `squash`. Save and close the editor. Git then opens the
commit-message editor for the combined commit message.

**Screenshot -- Interactive Rebase Squash**

![Screenshot](screenshots/Task_3.4_Screenshot_06_Interactive_Rebase_Squash.png)

After the squash operation completes, the three feature commits are
combined into one commit.

**Screenshot -- Squash Commit Completed**

![Screenshot](screenshots/Task_3.4_Screenshot_07_Squash_Commit_Completed.png)

------------------------------------------------------------------------

## 4. Verify the final Git history

``` bash
git log --oneline --graph --decorate --all
```

**Command breakdown:**

-   `git` --- executes Git.
-   `log` --- displays the commit history.
-   `--oneline` --- displays each commit on one line.
-   `--graph` --- displays the commit relationships as a graph.
-   `--decorate` --- displays branch and tag references.
-   `--all` --- displays commits from all branches.

This command displays the Git history and helps verify that the feature
branch has one clean commit on top of the latest `main` history.

**Screenshot -- Final Git History**

![Screenshot](screenshots/Task_3.4_Screenshot_08_Final_Git_History.png)

------------------------------------------------------------------------

## 5. Push the rewritten branch safely

``` bash
git push --force-with-lease origin feature/report
```

**Command breakdown:**

-   `git` --- executes Git.
-   `push` --- uploads the local feature branch changes to the GitHub
    repository.
-   `--force-with-lease` --- safely updates the remote branch after
    checking that it has not changed unexpectedly since the last fetch.
-   `origin` --- identifies the configured GitHub remote repository.
-   `feature/report` --- specifies the branch to push.

This command pushes the rewritten `feature/report` branch to GitHub
using the `--force-with-lease` option.

**Screenshot -- Force With Lease Push**

![Screenshot](screenshots/Task_3.4_Screenshot_09_Force_With_Lease_Push.png)

------------------------------------------------------------------------