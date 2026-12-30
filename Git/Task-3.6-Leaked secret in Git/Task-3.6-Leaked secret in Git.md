# Task 3.6 -- Leaked Secret in Git

- **Level:** Advanced
- **Real-time scenario:** Someone committed a file containing a fake AWS key. Handle it like a real incident.

---

## 1. Commit config.env containing the dummy AWS key and push it to the test repository

### Create config.env

```bash
echo "AWS_ACCESS_KEY_ID = AKIAFAKEKEY123456789" > config.env
```

This command creates a new file named `config.env` and writes the dummy AWS access key into it. The `>` operator creates the file or overwrites its existing content.

### Stage config.env

```bash
git add config.env
```

**Command breakdown:**

- `git` --- executes Git.
- `add` --- stages the changes for the commit.
- `config.env` --- the file to be staged.
- `git add config.env` --- adds the `config.env` file to the staging area.

### Commit the dummy secret

```bash
git commit -m "Add config with dummy aws key"
```

**Command breakdown:**

- `git` --- executes Git.
- `commit` --- saves the staged changes in Git history.
- `-m` --- specifies the commit message.
- `"Add config with dummy aws key"` --- the message describing the changes.

This command creates a commit containing the `config.env` file with the dummy AWS key.

**Screenshot -- Commit Dummy Secret**

![Screenshot](screenshots/Task_3.6_Step_2_Create_Config_Env.png)

![Screenshot](screenshots/Task_3.6_Step_3_Stage_Config_Env.png)

![Screenshot](screenshots/Task_3.6_Step_4_Commit_Dummy_Secret.png)

### Push the commit to GitHub

```bash
git push origin main
```

**Command breakdown:**

- `git` --- executes Git.
- `push` --- uploads local commits to the remote repository.
- `origin` --- the name of the configured remote GitHub repository.
- `main` --- the branch to push.

This command pushes the commit containing the dummy AWS key to the test GitHub repository.

**Screenshot -- Push Secret to GitHub**

![Screenshot](screenshots/Task_3.6_Step_5_Push_Secret_To_GitHub.png)

---

## 2. Contain the leaked secret

In a real security incident, the exposed AWS access key must be rotated or disabled FIRST to prevent unauthorized access.

**Incident note -- Step 1:**

Immediately rotate or disable the exposed keys to prevent unauthorized access.

---

## 3. Remove config.env from the current branch and prevent it from coming back

### Remove config.env

```bash
git rm config.env
```

**Command breakdown:**

- `git` --- executes Git.
- `rm` --- removes a file from the working directory and stages its deletion.
- `config.env` --- the file containing the dummy AWS key.
- `git rm config.env` --- removes the `config.env` file and stages its deletion.

**Screenshot -- Remove Config.env**

![Screenshot](screenshots/Task_3.6_Step_7_Remove_Config_Env.png)

### Add config.env to .gitignore

```bash
echo config.env >> .gitignore
```

This command appends `config.env` to the `.gitignore` file. The `>>` operator appends the text without overwriting the existing content.

**Screenshot -- Add Config.env to Gitignore**

![Screenshot](screenshots/Task_3.6_Step_8_Add_Config_Env_To_Gitignore.png)

### Stage .gitignore

```bash
git add .gitignore
```

**Command breakdown:**

- `git` --- executes Git.
- `add` --- stages the changes for the commit.
- `.gitignore` --- the file containing Git ignore rules.
- `git add .gitignore` --- stages the updated `.gitignore` file.

**Screenshot -- Stage Gitignore**

![Screenshot](screenshots/Task_3.6_Step_9_Stage_Gitignore.png)

### Commit the removal

```bash
git commit -m "Remove secret file"
```

**Command breakdown:**

- `git` --- executes Git.
- `commit` --- saves the staged changes in Git history.
- `-m` --- specifies the commit message.
- `"Remove secret file"` --- the message describing the changes.

This command commits the deletion of `config.env` and the updated `.gitignore` file.

**Screenshot -- Commit Secret Removal**

![Screenshot](screenshots/Task_3.6_Step_10_Commit_Secret_Removal.png)

### Push the cleanup commit

```bash
git push origin main
```

**Command breakdown:**

- `git` --- executes Git.
- `push` --- uploads local commits to the remote repository.
- `origin` --- the configured remote GitHub repository.
- `main` --- the branch to push.

This command pushes the cleanup commit to GitHub.

**Screenshot -- Push Cleanup to GitHub**

![Screenshot](screenshots/Task_3.6_Step_11_Push_Cleanup_To_GitHub.png)

---

## 4. Prove that the secret is still present in Git history

```bash
git log --all -p -S AKIAFAKEKEY
```

**Command breakdown:**

- `git` --- executes Git.
- `log` --- displays the commit history.
- `--all` --- searches across all references, including branches.
- `-p` --- displays the patch (changes) introduced by commits.
- `-S` --- searches for commits where the number of occurrences of a specified string changes.
- `AKIAFAKEKEY` --- the search string used to identify the dummy AWS key.

This command searches the Git history and displays the changes where the specified string was added or removed.

The output confirmed that:

- Commit `3516228` added `config.env` containing the dummy AWS key.
- Commit `459a217` deleted `config.env`.
- The dummy AWS key was still visible in the previous commit history.

Deleting the file from the current branch does not remove the secret from previous commits.

**Screenshot -- Secret in Git History**

![Screenshot](screenshots/Task_3.6_Step_12_Secret_In_Git_History.png)

---

## 5. Install protection using Gitleaks and enable GitHub Push Protection

### Install Gitleaks

```bash
winget install Gitleaks.Gitleaks
```

**Command breakdown:**

- `winget` --- Windows Package Manager.
- `install` --- installs an application.
- `Gitleaks.Gitleaks` --- the package identifier for the Gitleaks security-scanning tool.

This command installs Gitleaks on Windows to scan the Git repository for exposed secrets.

Gitleaks version `8.30.1` was installed successfully.

**Screenshot -- Install Gitleaks**

![Screenshot](screenshots/Task_3.6_Step_13_Install_Gitleaks.png)

### Scan the Git repository using Gitleaks

```bash
gitleaks detect --source . --verbose
```

**Command breakdown:**

- `gitleaks` --- executes the Gitleaks security scanner.
- `detect` --- searches for exposed secrets.
- `--source` --- specifies the directory or repository to scan.
- `.` --- represents the current directory.
- `--verbose` --- displays detailed scan information.

This command scans the Git repository and its history for exposed secrets.

**Scan result:**

- 21 commits scanned.
- Approximately 614 bytes scanned.
- Scan completed in 229 ms.
- Result: `no leaks found`.

**Screenshot -- Gitleaks Secret Scan**

![Screenshot](screenshots/Task_3.6_Step_15_Gitleaks_Secret_Scan.png)

### Enable GitHub Push Protection

Navigate to GitHub:

**Settings → Code security → Push protection for yourself**

Push protection was already enabled for the account.

This feature blocks commits containing supported secrets across public repositories on GitHub.

---

## 6. Five-line incident report

1. **What happened:** A dummy AWS access key was accidentally committed and pushed to the GitHub repository.
2. **Impact:** The exposed key was present in Git history and could be accessed through previous commits.
3. **What was rotated:** The exposed AWS access key must be rotated or disabled immediately.
4. **How history was cleaned:** Remove the secret from the complete Git history using `git filter-repo` or BFG, followed by an approved force push after security approval.
5. **Prevention:** Use Gitleaks scanning, GitHub Push Protection, and secure secret storage.

---
