# Task 3.2 -- Feature Branch and Merge

-   **Level:** Basic
-   **Real-time scenario:** Add a login page without touching the stable
    `main` branch until it is reviewed.

------------------------------------------------------------------------

## 1. Create a feature branch and commit twice

``` bash
git checkout -b feature/login
```

**Command breakdown:**

-   `git` --- runs Git.
-   `checkout` --- switches between branches.
-   `-b` --- creates a new branch and switches to it.
-   `feature/login` --- the name of the new branch.
-   `git checkout -b feature/login` --- creates a new branch named
    `feature/login` and moves the working directory to that newly
    created branch.

**Screenshot -- Create Feature Branch**

![Screenshot](screenshots/Task_3.2.2_Step_1_Create_Feature_Branch.png)

### Create the login page

``` bash
echo 'login page' > login.html
```

**Command breakdown:**

-   `echo` --- prints text.
-   `login page` --- the text content we want to write inside the file.
-   `>` --- creates or overwrites a file with the given text.
-   `login.html` --- the filename.
-   `echo 'login page' > login.html` --- creates an HTML file named
    `login.html` and writes the text `login page` inside it.

**Screenshot -- Create Login Page**

![Screenshot](screenshots/Task_3.2.3_Step_1_Create_Login_Page.png)

### Stage the file and create the first commit

``` bash
git add . && git commit -m "Add login page"
```

**Command breakdown:**

-   `git` --- runs Git.
-   `add` --- tells Git to stage changes.
-   `.` --- represents the current directory and its subdirectories.
-   `git add .` --- stages all eligible changes in the current directory
    and its subdirectories.
-   `&&` --- runs the second command only if the first command succeeds.
-   `commit` --- creates a new saved version of the staged changes in
    the local repository.
-   `-m` --- specifies the commit message.
-   `Add login page` --- the text message that describes what the commit
    contains.

**Screenshot -- First Commit: Login Page**

![Screenshot](screenshots/Task_3.2.3_Step_2_First_Commit_Login_Page.png)

### Add validation to the login page

``` bash
echo 'validation' >> login.html
```

**Command breakdown:**

-   `echo` --- prints the text.
-   `validation` --- the text we want to add to the file.
-   `>>` --- appends the new text on a new line without removing the
    existing content.
-   `login.html` --- the filename of the file to which we want to add
    the text.
-   `echo 'validation' >> login.html` --- adds the text `validation` on
    a new line at the end of the `login.html` file.

### Create the second commit

``` bash
git commit -am "Add validation"
```

**Command breakdown:**

-   `git` --- invokes Git.
-   `commit` --- creates a new commit in the Git repository.
-   `-a` --- automatically stages modifications and deletions of files
    already tracked by Git.
-   `-m` --- specifies the commit message.
-   `Add validation` --- the text message that describes the commit.
-   `git commit -am "Add validation"` --- stages changes to tracked
    files and creates a commit with the specified message.

**Screenshot -- Second Commit: Validation**

![Screenshot](screenshots/Task_3.2.4_Step_3_Second_Commit_Validation.png)

------------------------------------------------------------------------

## 2. Push the branch and open a Pull Request on GitHub

Push the feature branch to the remote repository:

``` bash
git push -u origin feature/login
```

**Command breakdown:**

-   `git` --- runs Git.
-   `push` --- uploads local commits to the remote Git repository.
-   `-u` --- shorthand for `--set-upstream`. It connects the local
    branch to the corresponding remote branch for future push and pull
    commands.
-   `origin` --- the name of the remote Git repository.
-   `feature/login` --- the branch whose local commits we want to
    upload.
-   `git push -u origin feature/login` --- uploads the `feature/login`
    branch and its commits to the GitHub repository and configures
    upstream tracking.

**Screenshot -- Push Feature Branch to GitHub**

![Screenshot](screenshots/Task_3.2_Step_2_Push_Feature_Branch_GitHub.png)

Open a Pull Request on GitHub and merge it using a merge commit.

**Screenshot -- Pull Request Created**

![Screenshot](screenshots/Task_3.2_Step_2_Pull_Request_Created.png)

**Screenshot -- Pull Request Merged**

![Screenshot](screenshots/Task_3.2_Step_2_Pull_Request_Merged.png)

------------------------------------------------------------------------

## 3. Update local `main` and delete the branch locally and remotely

Switch to the local `main` branch and pull the latest changes from
GitHub:

``` bash
git checkout main && git pull origin main
```

**Command breakdown:**

-   `git` --- runs Git.
-   `checkout` --- switches between branches.
-   `main` --- the branch we want to switch to.
-   `git checkout main` --- switches the current working branch from
    `feature/login` to `main`.
-   `&&` --- runs the second command only if the first command succeeds.
-   `pull` --- downloads changes from the remote repository and
    integrates them into the current branch.
-   `origin` --- the name of the remote repository.
-   `main` --- the remote branch from which we want updates.
-   `git pull origin main` --- gets the latest changes from GitHub's
    `main` branch and integrates them into the local `main` branch.

**Screenshot -- Update Local Main with Pull**

![Screenshot](screenshots/Task_3.2_Step_3_Update_Local_Main_Pull.png)

### Delete the local feature branch

``` bash
git branch -d feature/login
```

**Command breakdown:**

-   `git` --- invokes Git.
-   `branch` --- manages local branches.
-   `-d` --- safely deletes a local branch.
-   `feature/login` --- the name of the branch to delete.
-   `git branch -d feature/login` --- deletes the local `feature/login`
    branch.

**Screenshot -- Delete Local Feature Branch**

![Screenshot](screenshots/Task_3.2_Step_3_Delete_Local_Feature_Branch.png)

### Delete the remote feature branch

``` bash
git push origin --delete feature/login
```

**Command breakdown:**

-   `git` --- invokes Git.
-   `push` --- sends the requested update to the remote Git repository.
-   `origin` --- the remote GitHub repository.
-   `--delete` --- tells Git to delete the branch from the remote
    repository.
-   `feature/login` --- the name of the branch to delete.
-   `git push origin --delete feature/login` --- deletes the
    `feature/login` branch from GitHub.

**Screenshot -- Delete Remote Feature Branch**

![Screenshot](screenshots/Task_3.2_Step_3_Delete_Remote_Feature_Branch.png)

------------------------------------------------------------------------

## 4. Check the Git history and identify the merge commit

``` bash
git log --oneline --graph --decorate --all
```

**Command breakdown:**

-   `git` --- invokes Git.
-   `log` --- displays the commit history.
-   `--oneline` --- displays each commit on a single line.
-   `--graph` --- draws a text-based graph showing branch and merge
    relationships.
-   `--decorate` --- displays branch names and tags next to commits.
-   `--all` --- displays commits reachable from all available
    references, not just the current branch.
-   `git log --oneline --graph --decorate --all` --- displays the Git
    history as a compact graph, including the merge commit and its
    parent commits.

**Screenshot -- Git History Graph and Merge Commit**

![Screenshot](screenshots/Task_3.2_Step_4_Git_History_Graph_Merge_Commit.png)

------------------------------------------------------------------------

