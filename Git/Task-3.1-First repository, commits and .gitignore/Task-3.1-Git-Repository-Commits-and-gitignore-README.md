# Task 3.1 -- First repository, commits and `.gitignore`

-   **Level:** Basic
-   **Real-time scenario:** You start a new project. Commit it properly
    and make sure junk and secrets never get committed.

------------------------------------------------------------------------

## 1. Create and initialise the repository

``` bash
mkdir proedge-git-lab && cd proedge-git-lab
```

**Command breakdown:**

-   `mkdir` --- makes a directory.
-   `proedge-git-lab` --- the name of the directory.
-   `mkdir proedge-git-lab` --- creates a new directory named
    `proedge-git-lab`.
-   `cd` --- means change directory.
-   `cd proedge-git-lab` --- changes the current directory to
    `proedge-git-lab`.
-   `&&` --- runs the second command only if the first command succeeds.

Creates the project directory and changes the current working directory
to it.

**Screenshot -- Repository Initialization**

![Screenshot](screenshots/Task_3.1.1_Repository_Initialization.png)

## 2. Initialise Git

``` bash
git init -b main
```

**Command breakdown:**

-   `git` --- executes Git.
-   `init` --- stands for initialise. It initializes a new Git
    repository.
-   `-b` --- specifies the initial branch.
-   `main` --- the name of the branch.
-   `git init -b main` --- tells Git to start managing the project using
    version control and create an initial branch named `main`.

**Screenshot -- Git Initialization**

![Screenshot](screenshots/Task_3.1.1_Step_3_Git_Init.png)

## 3. Create the README file

``` bash
echo '# ProEdge Git Lab' > README.md
```

**Command breakdown:**

-   `echo` --- prints text to the terminal or redirects it elsewhere.
-   `# ProEdge Git Lab` --- the text we want to write.
-   `>` --- redirects the text output into the `README.md` file.
-   `README.md` --- the README file.
-   `echo '# ProEdge Git Lab' > README.md` --- creates a `README.md`
    file in the current working directory and writes `# ProEdge Git Lab`
    inside the file.

**Screenshot -- Create README**

![Screenshot](screenshots/Task_3.1.1_Step_4_Create_README.png)

## 4. Add the README file to the staging area

``` bash
git add README.md
```

**Command breakdown:**

-   `git` --- executes Git.
-   `add` --- adds changes to the staging area.
-   `README.md` --- the file we want to stage.
-   `git add README.md` --- tells Git to include the `README.md` file in
    the next commit. `git add` does not create a commit; it only
    prepares the file for committing.

**Screenshot -- Git Add README**

![Screenshot](screenshots/Task_3.1.2_Step_2_Git_Add_README.png)

## 5. Commit the README file

``` bash
git commit -m "Add README"
```

**Command breakdown:**

-   `git` --- executes Git.
-   `commit` --- saves staged changes as a commit.
-   `-m` --- specifies a commit message.
-   `Add README` --- the text message that describes what this commit
    does.
-   `git commit -m "Add README"` --- permanently records the staged
    `README.md` file in the local Git repository's history as a new
    commit.

## 6. Create the `.gitignore` file

Create a `.gitignore` file containing the following entries:

``` text
.env
*.log
node_modules/
.terraform/
*.tfstate
```

**Screenshot -- Add Ignore Patterns**

![Screenshot](screenshots/Task_3.1.3_Step_2_Add_Ignore_Patterns.png)

## 7. Create files and verify that Git ignores them

Create a `.env` file and a `test.log` file, then confirm that
`git status` does not show them.

**Screenshot -- Verify Ignored Files**

![Screenshot](screenshots/Task_3.1.4_Step_3_Verify_Ignored_Files.png)

## 8. Connect the local repository to GitHub

``` bash
git remote add origin https://github.com/<you>/proedge-git-lab.git
```

**Command breakdown:**

-   `git` --- executes Git.
-   `remote` --- manages connections to remote repositories.
-   `add` --- adds a new remote connection.
-   `origin` --- the standard name for the GitHub repository.
-   `https://github.com/<you>/proedge-git-lab.git` --- the URL of the
    GitHub repository.
-   `git remote add origin https://github.com/<you>/proedge-git-lab.git`
    --- connects the local Git repository, `proedge-git-lab`, to the
    GitHub repository.

**Screenshot -- Verify GitHub Remote**

![Screenshot](screenshots/Task_3.1.6_Step_4_Verify_GitHub_Remote.png)

## 9. Push the local commits to GitHub

``` bash
git push -u origin main
```

**Command breakdown:**

-   `git` --- executes Git.
-   `push` --- uploads local commits to GitHub.
-   `-u` --- sets the upstream connection so future pushes can use
    `git push`.
-   `origin` --- the GitHub remote repository.
-   `main` --- the branch we want to upload.
-   `git push -u origin main` --- uploads the local commits from the
    `main` branch to the `origin` remote and sets the upstream
    connection.

**Screenshot -- GitHub Push Verification**

![Screenshot](screenshots/Task_3.1.7_Step_6_GitHub_Push_Verification.png)

**Screenshot -- Verify GitHub Repository**

![Screenshot](screenshots/Task_3.1.7_Step_4_Verify_GitHub_repositry.png)

## 10. Check the Git history and identify what `HEAD` points to

``` bash
git log --oneline --graph --decorate
```

**Command breakdown:**

-   `git` --- executes Git.
-   `log` --- displays the commit history.
-   `--oneline` --- displays each commit on one line.
-   `--graph` --- shows the commit structure.
-   `--decorate` --- displays branch names and `HEAD` references.

**Screenshot -- Final Git History and HEAD Verification**

![Screenshot](screenshots/Task_3.1.8_Final_Git_History_and_HEAD_Verification.png)

