# Task 3.8 -- Tags, Releases and Rollback

-   **Level:** Advanced
-   **Real-time scenario:** Version `v1.1.0` caused problems in
    production. The team needs to identify the stable `v1.0.0` release,
    prepare a hotfix from that stable version, and bring the fix into
    `main`.
-   **Objective:** Practice annotated release tags, inspecting an older
    release, creating a hotfix branch, cherry-picking a fix, and
    publishing a GitHub Release.

------------------------------------------------------------------------

## 1. Create and push release tags

> **Important:** A Git tag points to a specific commit. Create `v1.0.0`
> when `main` is at the first stable release commit. Create `v1.1.0`
> only after the reports changes have been committed and the intended
> `v1.1.0` release commit is checked out.

### Create the first release tag

``` bash
git checkout main
git tag -a v1.0.0 -m "First release"
```

**Command breakdown:**

-   `git` -- runs the Git version-control command.
-   `checkout` -- switches the working tree to the specified branch or
    commit.
-   `main` -- selects the main branch, where the release commit is
    expected to exist.
-   `tag` -- creates, lists, or manages Git tags.
-   `-a` -- creates an *annotated tag*. Unlike a lightweight tag, it
    stores tagger information, the date, and a message.
-   `v1.0.0` -- the release tag name.
-   `-m` -- supplies the tag message without opening an editor.
-   `"First release"` -- describes this release.

`git tag -a v1.0.0 -m "First release"` creates an annotated tag named
`v1.0.0` pointing to the commit currently checked out. It does not
create a new commit or change the files.

Push the tag to GitHub:

``` bash
git push origin v1.0.0
```

**Command breakdown:**

-   `push` -- sends local Git references and their reachable commits to
    a remote repository.
-   `origin` -- the configured name of the GitHub remote.
-   `v1.0.0` -- pushes this specific tag, rather than every local tag.

This publishes the `v1.0.0` tag on GitHub.

**Screenshot -- Create and Push v1.0.0**

![Create and push
v1.0.0](screenshots/Task_3.8_Step_1_Create_And_Push_v1.0.0.png)

### Create the second release tag

After the reports feature has been implemented and committed on `main`,
create the next release tag:

``` bash
git checkout main
git tag -a v1.1.0 -m "Add reports"
git push origin v1.1.0
```

**Command breakdown:**

-   `git checkout main` -- switches to `main` so the tag is created from
    the intended main-branch commit.
-   `git tag` -- creates a tag reference.
-   `-a` -- creates an annotated tag with metadata.
-   `v1.1.0` -- names the release.
-   `-m "Add reports"` -- records the release description.
-   `git push origin v1.1.0` -- publishes this specific tag to GitHub.

**Full command meaning:** These commands tag the current `main` commit
as release `v1.1.0`, describing the reports addition, and push that tag
to GitHub. Confirm that `main` is at the correct reports release commit
before creating the tag.

**Screenshot -- Create and Push v1.1.0**

![Create and push
v1.1.0](screenshots/Task_3.8_Step_1_Create_And_Push_v1.1.0.png)

------------------------------------------------------------------------

## 2. List tags and inspect the old release

### List tags by creator date

``` bash
git tag --sort=-creatordate
```

**Command breakdown:**

-   `git` -- runs Git.
-   `tag` -- lists the tags when no tag name or creation option is
    supplied.
-   `--sort=` -- selects the field used to order the output.
-   `-creatordate` -- sorts by creator date in descending order (newest
    first). The leading minus sign means descending order.

**Full command meaning:** Lists the repository's tags with the most
recently created tag first. Annotated tags have a tagger date; for
lightweight tags, Git uses the referenced commit date.

### Check out the stable release

``` bash
git checkout v1.0.0
```

**Command breakdown:**

-   `git` -- runs Git.
-   `checkout` -- updates the working tree to a branch or commit.
-   `v1.0.0` -- identifies the stable release tag to inspect.

**Full command meaning:** Switches the working tree to the exact commit
referenced by `v1.0.0`, allowing the team to inspect the older release's
source code.

**Important:** Checking out a tag directly places Git in a *detached
HEAD* state. You are viewing that tagged commit, not working on a
branch. Do not make ongoing changes here. Create a branch from the tag
for the hotfix in the next section.

**Screenshot -- Check Out Old Release v1.0.0**

![Check out old release
v1.0.0](screenshots/Task_3.8_Step_2_Checkout_Old_Release_v1.0.0.png)

------------------------------------------------------------------------

## 3. Prepare a hotfix from the stable tag

A hotfix is a small, urgent code change made to correct a production
issue. In this exercise, the fix starts from the known stable `v1.0.0`
release, rather than from the newer release that has the problem.

### Create a hotfix branch from v1.0.0

``` bash
git checkout -b hotfix/1.0.1 v1.0.0
```

**Command breakdown:**

-   `git` -- runs Git.
-   `checkout` -- switches the working tree to a branch or commit.
-   `-b` -- creates a new branch and switches to it immediately.
-   `hotfix/1.0.1` -- the new branch name. The name identifies the
    intended hotfix version.
-   `v1.0.0` -- the starting point for the branch.

**Full command meaning:** Creates and switches to `hotfix/1.0.1`,
starting from the exact commit referenced by the stable `v1.0.0` tag.
The hotfix branch therefore contains the stable release code as its
starting point.

**Screenshot -- Create Hotfix Branch**

![Create hotfix
branch](screenshots/Task_3.8_Step_3_Create_Hotfix_Branch.png)

### Fix the bug and commit the change

Make the required bug fix in the appropriate tracked file. The task does
not prescribe a particular application file or code change, so use the
bug scenario from your lab and save the corrected file.

Check the changes before committing:

``` bash
git status
git diff
```

-   `git status` -- shows the current branch and the state of modified,
    staged, and untracked files.
-   `git diff` -- displays unstaged changes to tracked files so you can
    review the fix.

Commit the fix:

``` bash
git add <fixed-file>
git commit -m "Fix crash"
```

**Command breakdown:**

-   `add` -- stages the specified file's changes for the next commit.
-   `<fixed-file>` -- replace this placeholder with the actual path of
    the file you fixed. Do not type the angle brackets.
-   `commit` -- records the staged snapshot in Git history.
-   `-m` -- supplies the commit message.
-   `"Fix crash"` -- describes the bug fix.

**Full command meaning:** Stages the corrected file and records the
hotfix as a new commit on `hotfix/1.0.1`.

The shorter command from the task is:

``` bash
git commit -am "Fix crash"
```

-   `-a` -- automatically stages modifications and deletions of files
    Git already tracks.
-   `-m` -- supplies the commit message.

This shortcut does **not** include new, untracked files. Use `git add`
followed by `git commit` when the fix creates a new file, or when you
want to stage only selected changes.

**Screenshot -- Commit Hotfix**

![Commit hotfix](screenshots/Task_3.8_Step_3_Commit_Hotfix.png)

### Tag the hotfix release

``` bash
git tag -a v1.0.1 -m "Hotfix"
```

**Command breakdown:**

-   `tag` -- creates a Git tag.
-   `-a` -- creates an annotated tag containing tag metadata.
-   `v1.0.1` -- identifies the hotfix release.
-   `-m "Hotfix"` -- records the tag message.

**Full command meaning:** Creates the annotated release tag `v1.0.1` at
the current commit on the hotfix branch. Run this after the hotfix
commit so the tag points to the fix.

Publish the hotfix branch and tag:

``` bash
git push -u origin hotfix/1.0.1
git push origin v1.0.1
```

-   `-u` -- sets `origin/hotfix/1.0.1` as the upstream tracking branch
    for the local hotfix branch.
-   `origin` -- the GitHub remote.
-   `hotfix/1.0.1` -- the branch being published.
-   `git push origin v1.0.1` -- publishes the hotfix release tag.

------------------------------------------------------------------------

## 4. Bring the hotfix into main with cherry-pick

The hotfix was created from `v1.0.0`. The fix must also be applied to
the current `main` branch so the main development line receives the
correction.

### Identify the hotfix commit ID

While on the hotfix branch, run:

``` bash
git log -1 --oneline
```

**Command breakdown:**

-   `log` -- displays commit history.
-   `-1` -- shows only the latest commit.
-   `--oneline` -- displays the commit ID and subject on one line.

Copy the commit ID of the `Fix crash` commit. The ID is unique to that
commit in the repository.

### Cherry-pick the hotfix commit onto main

``` bash
git checkout main
git cherry-pick <commit-id>
```

Replace `<commit-id>` with the actual hotfix commit ID you copied. Do
not type the angle brackets.

**Command breakdown:**

-   `git checkout main` -- switches to the main branch.
-   `cherry-pick` -- applies the changes introduced by an existing
    commit and creates a new commit on the current branch.
-   `<commit-id>` -- identifies the exact hotfix commit to apply.

**Full command meaning:** Switches to `main` and applies the hotfix
commit's changes to it. Git creates a new commit on `main`; this new
commit has a different commit ID from the original hotfix commit, even
though it applies the same change.

If Git reports a conflict: 1. Open each conflicted file and resolve the
conflict markers. 2. Stage the resolved files with
`git add <resolved-file>`. 3. Complete the operation with
`git cherry-pick --continue`. 4. If you need to abandon the cherry-pick,
use `git cherry-pick --abort`.

Verify the result:

``` bash
git log --oneline --graph --decorate --all
```

Then publish the updated main branch:

``` bash
git push origin main
```

**Screenshot -- Cherry-Pick Hotfix to Main**

![Cherry-pick hotfix to
main](screenshots/Task_3.8_Step_4_Cherry_Pick_Hotfix_To_Main.png)

------------------------------------------------------------------------

## 5. Create a GitHub Release and understand tag-based deployment

### Create a GitHub Release

1.  Open the project repository on GitHub.
2.  Go to **Releases** (or **Tags**, then choose the option to create a
    release).
3.  Select **Draft a new release**.
4.  Choose the existing tag `v1.0.1`. Do not create a different tag by
    mistake.
5.  Use a release title such as `v1.0.1 - Production Hotfix`.
6.  Add release notes describing the issue, the fix, and the stable
    version from which the hotfix was prepared.
7.  Publish the release.

**Example release notes:**

``` text
## v1.0.1 - Production Hotfix

### Fixes
- Fixed the production crash addressed by this hotfix.

### Base version
- Prepared from the stable v1.0.0 release.

### Deployment
- Deploy this release using the CI/CD workflow triggered by the v1.0.1 tag.
```

The release notes above are a template. Replace the generic bug
description with the actual issue and fix from your lab.

### How CI/CD would deploy tag v1.0.1

A typical tag-based CI/CD workflow works as follows:

1.  A developer pushes the `v1.0.1` tag to GitHub.
2.  The CI/CD workflow is configured to trigger on version tags such as
    `v*` or a more specific pattern.
3.  The pipeline checks out the exact commit referenced by `v1.0.1`.
4.  It installs dependencies and runs automated tests.
5.  It builds and validates the release artifact, such as a container
    image.
6.  It publishes the artifact with an immutable version label, for
    example `myapp:v1.0.1`.
7.  After the required approval or deployment checks, the CD stage
    deploys that exact artifact to production.
8.  The deployment is verified using health checks and application
    monitoring.

**Important:** A GitHub Release does not automatically deploy an
application. Deployment happens only when a CI/CD workflow has been
configured to respond to the tag or release event and has the required
permissions, secrets, and deployment steps.

------------------------------------------------------------------------

## 6. Verify the expected result

Run:

``` bash
git tag --sort=-creatordate
```

Confirm that these tags exist locally:

-   `v1.0.0`
-   `v1.1.0`
-   `v1.0.1`

Check that the hotfix is present on `main`:

``` bash
git checkout main
git log --oneline --decorate -10
```

Check the remote tags and branches:

``` bash
git ls-remote --tags origin
git ls-remote --heads origin
```

**Expected result:**

-   Release tags `v1.0.0`, `v1.1.0`, and `v1.0.1` exist.
-   The `hotfix/1.0.1` branch contains the hotfix commit.
-   The hotfix change has also been cherry-picked into `main`.
-   The `v1.0.1` tag points to the original hotfix commit on the hotfix
    branch.
-   The GitHub repository contains the published `v1.0.1` tag and its
    GitHub Release.

> **Note:** The cherry-picked commit on `main` is a separate commit from
> the original hotfix commit. The `v1.0.1` tag remains attached to the
> original hotfix commit unless you deliberately move it.


