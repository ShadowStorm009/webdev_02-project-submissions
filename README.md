# Web Development 101 — Project Submissions

Welcome! This repository collects completed Web Development 101 assignments. Submit your work by opening a **Pull Request (PR)** from your own fork.

> **Do not upload files directly to the original repository or try to push to it.** Fork it, work in your fork, and ask the TA to review your work through a PR.

## Projects

Complete only the project or projects assigned to you. Read the matching instructions before starting:

| Project | Assignment instructions | Starter code |
| --- | --- | --- |
| Task Management App — Feature Enhancement | [Task Management instructions](./class-projects/task-management/README.md) | [Download Task Management starter ZIP](./class-projects/task-management/task-management-starter.zip) |
| Type Master — Monkeytype Clone | [Type Master instructions](./class-projects/type-master/README.md) | [Download Type Master starter ZIP](./class-projects/type-master/type-master-starter.zip) |

## Prerequisites

Before submitting, you will need:

- **Git** installed on your computer. Install it from [git-scm.com/downloads](https://git-scm.com/downloads). After installing, open a new terminal and run `git --version` to check.
- A **GitHub account**. Create one at [github.com/signup](https://github.com/signup).
- **VS Code** or another code editor.
- Basic knowledge of **HTML, CSS, and JavaScript**.

## Submission instructions

Follow these steps in order. Commands below work in VS Code's terminal, Windows Terminal, macOS Terminal, or another shell with Git installed.

### Step 1: Fork the repository

1. Open the original TA repository on GitHub (the page where you are reading these instructions).
2. Click **Fork** near the top-right of the page.
3. If prompted, choose your GitHub account as the destination.

A **fork** is your own GitHub copy of the TA repository. You can push your work to your fork without changing the original repository.

### Step 2: Clone your fork

On your fork's GitHub page, click **Code**, copy its HTTPS URL, then run:

```bash
git clone https://github.com/YOUR_USERNAME/webdev101-project-submissions.git
cd webdev101-project-submissions
```

Replace `YOUR_USERNAME` with your GitHub username. `git clone` downloads your fork to your computer; `cd` moves the terminal into the downloaded folder.

### Step 3: Create a branch

```bash
git checkout -b ROLL_NUMBER-STUDENT_NAME
```

Replace the placeholders with your roll number and name. For example:

```bash
git checkout -b 26BCS12345-Student-Name
```

A **branch** is a separate place to prepare one set of changes. It keeps your submission separate from the `main` branch and makes it easier to review.

### Step 4: Create your submission folder

Inside the repository, create one folder named `ROLL_NUMBER_STUDENT_NAME`. Put only your assigned project folder or folders inside it:

```text
submissions/
└── 26BCS12345_Student_Name/
    ├── task-management/
    └── type-master/
```

Use your own roll number and name. Include only the project or projects assigned to you; you do not have to submit both.

### Step 5: Add your project files

- Copy the completed project files into the matching folder, such as `submissions/26BCS12345_Student_Name/task-management/`.
- For Type Master, use `type-master/` instead.
- Submit only your own assigned work. Do not edit or copy another student's submission.
- Do not include `node_modules`, unnecessary generated files, unrelated folders, passwords, API keys, or other credentials.
- Check the project-specific instructions for requirements and testing expectations.

### Step 6: Stage and commit your changes

From the repository folder, run:

```bash
git add .
git commit -m "Add project submission - ROLL_NUMBER"
```

`git add .` stages the changed files you intend to include. `git commit` saves a named snapshot of those staged changes in your local branch. Replace `ROLL_NUMBER` with your roll number.

If Git asks you to identify yourself, configure the name and email associated with your GitHub account:

```bash
git config --global user.name "Your Name"
git config --global user.email "YOUR_GITHUB_EMAIL"
```

Then run the `git commit` command again.

### Step 7: Push your branch

```bash
git push origin ROLL_NUMBER-STUDENT_NAME
```

Replace the branch placeholder with the name you used in Step 3. `origin` is your fork: this command uploads your branch to your GitHub account, **not** to the original TA repository.

### Step 8: Open a Pull Request

1. Open **your fork** on GitHub.
2. If GitHub shows **Compare & pull request**, click it. Otherwise, open the **Pull requests** tab and click **New pull request**.
3. Make sure the **base repository** is the original TA repository, not your fork.
4. Set the **base branch** to `main`.
5. Set the **head repository** (also called the compare repository) to your fork.
6. Set the **compare branch** to the branch you pushed for this submission.
7. Check the file list. It should contain only your own folder under `submissions/`.
8. Enter a meaningful title using the format in [Submission naming convention](#submission-naming-convention).
9. Fill in the PR description using the [Pull Request template](./.github/PULL_REQUEST_TEMPLATE.md).
10. Click **Create pull request**.

#### Base and head: what to select

| GitHub field | Meaning | Example |
| --- | --- | --- |
| Base repository | Where the reviewed changes will go | Original TA repository, `TA_USERNAME/webdev101-project-submissions` |
| Base branch | The destination branch in that repository | `main` |
| Head repository | Where your changes currently live | Your fork, `YOUR_USERNAME/webdev101-project-submissions` |
| Compare branch | The branch containing your submission | `26BCS12345-Student-Name` |

In short, your PR asks GitHub to compare **your fork's submission branch** with **the original repository's `main` branch**.

### Step 9: After opening your PR

Opening a PR does not mean your assignment is approved. The TA will review it and may request changes.

If changes are requested:

1. Make them in the **same local branch** used for the PR.
2. Stage and commit the changes:

   ```bash
   git add .
   git commit -m "Address submission feedback"
   ```

3. Push that same branch:

   ```bash
   git push origin ROLL_NUMBER-STUDENT_NAME
   ```

The existing PR updates automatically. **Do not open a new PR** for requested changes.

## Submission naming convention

| Item | Format | Example |
| --- | --- | --- |
| Student folder | `26bcsXXXXX_STUDENT_NAME` | `26BCS12345_Student_Name` |
| PR title | `[PROJECT_NAME] ROLL_NUMBER - STUDENT_NAME` | `[Task Management] 26BCS12345 - Student Name` |
| PR title | `[PROJECT_NAME] ROLL_NUMBER - STUDENT_NAME` | `[Type Master] 26BCS12345 - Student Name` |

The folder name must start with `26BCS` and five digits, followed by an underscore and your name. Name parts are separated with underscores; capitalization does not matter. Use the project name that applies to the files in your PR. If you have been assigned both projects and submit them together, put both project folders under the same student folder, mention both in the title, and describe both in the PR body.

## Important rules

- Use **one submission folder per student**.
- Do not submit directly to `main` or push directly to the original repository.
- Do not modify another student's files.
- Do not submit `node_modules` or unnecessary files.
- Never include passwords, API keys, tokens, or other sensitive credentials.
- Do not create multiple PRs for the same project. Keep requested fixes in the original PR.
- Run your project locally before submitting it.
- Write meaningful commit messages.
- Follow the project-specific instructions linked above.

## Automatic Pull Request validation

The [PR validation workflow](./.github/workflows/validate-pr.yml) runs when a PR is opened, reopened, updated with new commits, or edited. It checks the PR's changed paths against its base branch:

- Every changed file must be inside `submissions/`.
- All files in the PR must belong to exactly one folder named `26bcsXXXXX_STUDENT_NAME`.
- That student folder may contain `task-management/`, `type-master/`, or both.
- Renames are checked at both their old and new paths; added, modified, and deleted files are checked too.

If a check fails, its message identifies the path or folder rule to fix. The workflow only checks file paths; it does not run submitted HTML or JavaScript, approve PRs, or merge them. A passing check is not assignment approval—the TA still reviews each submission.

## Common errors and troubleshooting

### “Git is not recognized” or “command not found”

Git is not installed or your terminal has not picked up the installation. Install it from [git-scm.com/downloads](https://git-scm.com/downloads), close and reopen your terminal, then check:

```bash
git --version
```

### Authentication errors

When using HTTPS, GitHub may open a browser sign-in or ask you to authenticate. Complete the GitHub sign-in/authorization flow. Do not put your GitHub password, personal access token, or other secret in a repository or share it in a PR. If prompted for a password in a terminal, use GitHub's currently supported authentication method rather than your account password.

### “Repository not found”

Check that the URL is spelled correctly, that `YOUR_USERNAME` was replaced with your username, and that the repository name is exactly `webdev101-project-submissions`. Copy the HTTPS URL from your fork's **Code** button and try cloning again.

### “Permission denied” when pushing

You may be trying to push to the original TA repository instead of your fork, or GitHub authentication may not be complete. Check your remotes:

```bash
git remote -v
```

`origin` should point to `https://github.com/YOUR_USERNAME/webdev101-project-submissions.git`. If it points somewhere else, replace it with your fork's URL:

```bash
git remote set-url origin https://github.com/YOUR_USERNAME/webdev101-project-submissions.git
```

Then push your branch again. Students should not request write access to the original repository.

### “Branch not found”

List your local branches and switch to your submission branch:

```bash
git branch
git checkout ROLL_NUMBER-STUDENT_NAME
```

If you have not created it yet, create it with:

```bash
git checkout -b ROLL_NUMBER-STUDENT_NAME
```

Use the exact same branch name in the push command.

### “No changes to commit”

Check whether your files are in the correct `submissions/ROLL_NUMBER_STUDENT_NAME/` folder and whether they are already committed:

```bash
git status
```

If Git reports untracked or modified files, stage them with `git add .` and commit again. If it says the working tree is clean, there may be nothing new to commit. Confirm that your editor saved the files and that they are not excluded by `.gitignore`.

### I cannot find “Compare & pull request”

Open the **Pull requests** tab on your fork and choose **New pull request**. Select the original repository and its `main` branch as the base, then your fork and submission branch as the head.

### I accidentally pushed to the wrong repository

Stop before opening a PR. Check the remote:

```bash
git remote -v
```

Set `origin` to your own fork, then push the submission branch:

```bash
git remote set-url origin https://github.com/YOUR_USERNAME/webdev101-project-submissions.git
git push -u origin ROLL_NUMBER-STUDENT_NAME
```

If a branch or PR was already created in the wrong place, tell the TA rather than deleting or force-pushing unfamiliar changes.

### Merge conflicts

If GitHub says your PR has conflicts with the original `main` branch, update your branch with the original repository's latest changes:

```bash
git remote add upstream https://github.com/TA_USERNAME/webdev101-project-submissions.git
git fetch upstream
git checkout ROLL_NUMBER-STUDENT_NAME
git merge upstream/main
```

Replace `TA_USERNAME` with the account that owns the original repository. If `upstream` is already configured, skip `git remote add upstream`. Open each conflicted file, keep the correct content, and remove Git's conflict marker lines (`<<<<<<<`, `=======`, and `>>>>>>>`). Then run:

```bash
git add .
git commit -m "Resolve merge conflicts"
git push origin ROLL_NUMBER-STUDENT_NAME
```

If you are unsure which content to keep, ask the TA for help before committing.

## Final submission checklist

- [ ] I read the instructions for the project(s) assigned to me.
- [ ] I used the existing starter project as required by the assignment.
- [ ] My folder is named `ROLL_NUMBER_STUDENT_NAME`.
- [ ] My project files are inside the matching folder under `submissions/`.
- [ ] I included only my assigned project(s) and did not change another student's files.
- [ ] I did not include `node_modules`, unrelated files, passwords, API keys, or credentials.
- [ ] I ran the project locally and checked the required functionality.
- [ ] I created and pushed a separate branch on my fork.
- [ ] My PR targets the original TA repository's `main` branch.
- [ ] My PR title and description are complete, and the changed files belong only to me.
