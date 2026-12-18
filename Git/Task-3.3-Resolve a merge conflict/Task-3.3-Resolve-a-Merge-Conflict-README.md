# Task 3.3 -- Resolve a Merge Conflict

-   **Level:** Intermediate
-   **Real-time scenario:** Two developers changed the same line of
    `config.txt`. Git cannot decide which change to keep, so the
    conflict must be resolved.

------------------------------------------------------------------------

## 1. Set up the merge conflict

### Create the initial configuration file and commit it

``` bash
echo 'timeout=30' > config.txt && git add . && git commit -m "Add config"
```

**Command breakdown:**

-   `echo` --- prints the specified text.
-   `'timeout=30'` --- the initial configuration value.
-   `>` --- creates the file or overwrites its existing content with the
    specified text.
-   `config.txt` --- the name of the configuration file.
-   `&&` --- runs the next command only if the previous command
    succeeds.
-   `git add .` --- stages all eligible changes in the current directory
    and its subdirectories.
-   `git commit` --- saves the staged changes in the local repository's
    history.
-   `-m` --- specifies the commit message.
-   `Add config` --- the message describing the commit.

This command creates `config.txt` with the value `timeout=30`, stages
the file, and commits it with the message `Add config`.

**Screenshot -- Task Description**

![Screenshot](screenshots/Task_3.3_Screenshot_01_Description.png)

### Create Developer A's branch and change the configuration value

``` bash
git checkout -b dev-a && echo 'timeout=60' > config.txt && git commit -am "A: timeout 60"
```

**Command breakdown:**

-   `git` --- executes Git.
-   `checkout` --- switches between branches.
-   `-b` --- creates a new branch and switches to it.
-   `dev-a` --- the new branch name for Developer A.
-   `git checkout -b dev-a` --- creates a separate branch named `dev-a`
    from `main` and switches to it.
-   `echo` --- writes the specified text.
-   `'timeout=60'` --- the new configuration value for Developer A.
-   `>` --- replaces the existing file content with the new text.
-   `config.txt` --- the name of the configuration file.
-   `git commit` --- saves the changes in the repository history.
-   `-a` --- automatically stages modifications and deletions of files
    already tracked by Git.
-   `-m` --- specifies the commit message.
-   `A: timeout 60` --- the message associated with the commit.

This command creates the `dev-a` branch, changes the timeout value from
`30` to `60`, and saves Developer A's change as a separate commit on the
`dev-a` branch.

**Screenshot -- Developer A Commit**

![Screenshot](screenshots/Task_3.3_Screenshot_02_Dev_A_Commit.png)

**Screenshot -- Developer A Configuration Change**

![Screenshot](screenshots/Task_3.3_Screenshot_02_Dev_A_Config_Change.png)

### Create Developer B's branch and change the configuration value

``` bash
git checkout main && git checkout -b dev-b && echo 'timeout=90' > config.txt && git commit -am "B: timeout 90"
```

**Command breakdown:**

-   `git` --- executes Git.
-   `checkout` --- switches between branches.
-   `main` --- the branch to which we want to switch.
-   `git checkout main` --- switches to the `main` branch.
-   `&&` --- runs the next command only if the previous command
    succeeds.
-   `git checkout -b dev-b` --- creates a separate branch named `dev-b`
    from `main` and switches to it.
-   `echo` --- writes the specified text.
-   `'timeout=90'` --- the new configuration value for Developer B.
-   `>` --- replaces the existing file content with the new text.
-   `config.txt` --- the name of the configuration file.
-   `git commit -am "B: timeout 90"` --- automatically stages
    modifications to tracked files and creates a commit with the message
    `B: timeout 90`.

This command creates the `dev-b` branch from `main`, changes the timeout
value to `90`, and saves the change as a separate commit on `dev-b`.

**Screenshot -- Developer B Commit**

![Screenshot](screenshots/Task_3.3_Screenshot_03_Dev_B_Commit.png)

### Merge Developer B's branch into Developer A's branch

``` bash
git checkout dev-a && git merge dev-b
```

**Command breakdown:**

-   `git` --- executes Git.
-   `checkout` --- switches between branches.
-   `dev-a` --- the branch to which we want to switch.
-   `git checkout dev-a` --- switches to the `dev-a` branch.
-   `&&` --- runs the next command only if the previous command
    succeeds.
-   `merge` --- combines changes from another branch into the current
    branch.
-   `dev-b` --- the branch from which we want to bring changes into the
    current branch, `dev-a`.
-   `git merge dev-b` --- attempts to merge the changes from `dev-b`
    into `dev-a`.

Because both branches changed the same line in `config.txt`, Git cannot
automatically determine which value to keep and reports a merge
conflict.

**Screenshot -- Merge Conflict**

![Screenshot](screenshots/Task_3.3_Screenshot_04_Merge_Conflict.png)

------------------------------------------------------------------------

## 2. Resolve the conflict in `config.txt`

Open `config.txt`. The file contains Git conflict markers:

``` text
<<<<<<< HEAD
timeout=60
=======
timeout=90
>>>>>>> dev-b
```

-   `<<<<<<< HEAD` --- marks the beginning of the changes in the current
    branch.
-   `=======` --- separates the changes from the two branches.
-   `>>>>>>> dev-b` --- marks the end of the incoming branch's changes.

Decide the final configuration value. For example, keep `timeout=60`,
and remove all conflict markers so that the file contains only the
selected value.

**Screenshot -- Conflict Resolved**

![Screenshot](screenshots/Task_3.3_Screenshot_05_Conflict_Resolved.png)

------------------------------------------------------------------------

## 3. Finish the merge

### Stage the resolved configuration file

``` bash
git add config.txt
```

**Command breakdown:**

-   `git` --- executes Git.
-   `add` --- stages the file for the next commit.
-   `config.txt` --- the file we want to stage.
-   `git add config.txt` --- stages the resolved `config.txt` file so
    that the resolution can be included in the merge commit.

### Create the merge commit

``` bash
git commit
```

**Command breakdown:**

-   `git` --- executes Git.
-   `commit` --- creates a commit in the Git repository.
-   `git commit` --- completes the merge by creating a merge commit
    using the staged conflict resolution. Git opens the configured text
    editor so the merge commit message can be reviewed or edited.

**Screenshot -- Merge Commit**

![Screenshot](screenshots/Task_3.3_Screenshot_06_Merge_Commit.png)

------------------------------------------------------------------------

## 4. Abort practice

Repeat the merge and run `git merge --abort` to back out of the merge
safely.

To recreate the conflict after the merge commit, the task practice uses:

``` bash
git reset --hard HEAD~1
```

**Command breakdown:**

-   `git` --- executes Git.
-   `reset` --- moves the current branch pointer to another commit.
-   `--hard` --- resets the working directory and staging area to match
    the selected commit.
-   `HEAD~1` --- refers to the parent commit immediately before the
    current commit.
-   `git reset --hard HEAD~1` --- moves the current branch back by one
    commit and resets the working directory and staging area to match
    that commit.

After recreating the merge conflict, abort the merge:

``` bash
git merge --abort
```

**Command breakdown:**

-   `git` --- executes Git.
-   `merge` --- combines changes from another branch into the current
    branch.
-   `--abort` --- cancels the merge in progress and restores the branch
    to its state before the merge started.
-   `git merge --abort` --- cancels the merge currently in progress.

**Screenshot -- Merge Commit**

![Screenshot](screenshots/Task_3.3_Screenshot_07_Merge_Abort.png)


------------------------------------------------------------------------


