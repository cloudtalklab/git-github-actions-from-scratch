# Git and GitHub Actions From Scratch

This is the companion repository for the Cloud Talk Lab beginner training videos. It has the same commands, files, and workflow that are shown in both videos. No prior experience is needed.

- [Part 1: Git From Scratch](https://youtu.be/VwUWQr7pj3E)
- [Part 2: GitHub Actions From Scratch](https://youtu.be/9h7DR6woWqI)
- More training videos: [Cloud Talk Lab on YouTube](https://www.youtube.com/@cloudtalklab)

Git saves snapshots of a folder on your computer, called commits. GitHub stores those commits online so you can back them up and share them. GitHub Actions runs checks automatically when you push your changes to GitHub.

## What's in this repository

| File | What it is |
| --- | --- |
| [examples/my-first-project/README.md](examples/my-first-project/README.md) | The README you end up with after Part 1 |
| [.github/workflows/first-check.yml](.github/workflows/first-check.yml) | The workflow from Part 2 |
| .gitignore | Files Git should leave out of your commits |
| LICENSE | MIT license |

Follow along in a new folder of your own, as shown in the videos. You can also [fork this repository](https://github.com/cloudtalklab/git-github-actions-from-scratch/fork) to get a ready-made copy under your own GitHub account, but starting from scratch lets you type every command yourself.

## Part 1: Git From Scratch

Use Terminal on a Mac or Linux, or Git Bash on Windows.

### Step 1: Check Git and set your identity

```bash
git --version
```

If Git isn't installed, download it from [git-scm.com](https://git-scm.com/downloads). Then replace the name and email below with your own. These details are recorded in every commit you make, so you can use your [GitHub noreply email address](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address) if you don't want your personal email to be public.

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --list
```

If the list doesn't exit on its own, press q.

### Step 2: Create your first repository

```bash
mkdir my-first-project
cd my-first-project
git init -b main
echo "# My First Project" > README.md
git status
```

Git shows README.md as an untracked file because it hasn't been saved in a commit yet.

### Step 3: Stage and commit

Staging picks the changes for your next snapshot. Committing saves that snapshot with a short message.

```bash
git add README.md
git status
git commit -m "Add project readme"
git log --oneline
```

Your commit IDs will be different from the ones in the video. That's normal.

### Step 4: Work on a branch and merge it

```bash
git switch -c add-notes
echo "Step 1 complete" >> README.md
git add README.md
git commit -m "Add step one note"
git switch main
git merge add-notes
```

A single > writes a file and replaces whatever was in it. >> adds to the end of the file. Your README.md should now match [the sample file](examples/my-first-project/README.md).

### Step 5: Connect and push to GitHub

Sign in to GitHub, create a new repository named my-first-project, and leave it empty. Don't add a README, .gitignore, or license there. Then run these commands, replacing your-username with your GitHub username:

```bash
git branch -M main
git remote add origin https://github.com/your-username/my-first-project.git
git push -u origin main
```

GitHub will ask you to sign in through your browser or with a personal access token. Your GitHub account password won't work here.

## Part 2: GitHub Actions From Scratch

Continue in your my-first-project folder from Part 1.

If you skipped Part 1, fork this repository instead and open the Actions tab on your fork to enable workflows. Then clone or open your own fork to make changes.

### Step 1: Create the workflows folder

```bash
mkdir -p .github/workflows
ls -a
ls .github
```

GitHub looks for automation files in .github/workflows.

### Step 2: Write your first workflow file

Create a file named .github/workflows/first-check.yml in a text editor and paste in the contents of [first-check.yml](.github/workflows/first-check.yml):

```yaml
name: First Check

on: [push]

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run a simple check
        run: echo "Hello Cloud Talk Lab"
```

You can also create it from Terminal or Git Bash:

```bash
cat > .github/workflows/first-check.yml <<'EOF'
name: First Check

on: [push]

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run a simple check
        run: echo "Hello Cloud Talk Lab"
EOF
```

| Part | Meaning |
| --- | --- |
| name | The title people see on GitHub |
| on: [push] | The trigger. The workflow starts every time you push. |
| jobs and runs-on | The work, here a job called check on a fresh Linux computer |
| steps | Actions inside the job, done in order |
| actions/checkout@v4 | Copies your repository onto that Linux computer |
| run | The command to run. Here it prints Hello Cloud Talk Lab. |

Use spaces, not tabs, to indent YAML files.

### Step 3: Commit and push

```bash
git add .github/workflows/first-check.yml
git commit -m "Add first GitHub Actions workflow"
git push
```

### Step 4: See the green check

Open your repository on GitHub and click the **Actions** tab. Open the run named **First Check**, then click the **check** job. Open **Run a simple check** to see Hello Cloud Talk Lab. A green checkmark means every step passed. You can also see these runs in [Cloud Talk Lab's Actions tab](https://github.com/cloudtalklab/git-github-actions-from-scratch/actions).

### Step 5: Make the workflow fail on purpose

In your own copy of .github/workflows/first-check.yml, change this line:

```yaml
        run: echo "Hello Cloud Talk Lab"
```

to:

```yaml
        run: exit 1
```

Any exit code other than 0 tells GitHub that the step failed. Save the file, then commit and push:

```bash
git add .github/workflows/first-check.yml
git commit -m "Make the workflow fail on purpose"
git push
```

In the Actions tab, open the new run. It has a red X. Click the **check** job and then **Run a simple check**. The log ends with:

```text
Process completed with exit code 1.
```

### Step 6: Fix it and get back to green

Change the line back to:

```yaml
        run: echo "Hello Cloud Talk Lab"
```

Then save, commit, and push again:

```bash
git add .github/workflows/first-check.yml
git commit -m "Fix the workflow"
git push
```

The new run in the Actions tab should have a green checkmark.

## Optional additions

A pull request is a request to merge changes from one branch into another. If you want the same check to run when someone opens a pull request, change the trigger line in your own workflow to:

```yaml
on: [push, pull_request]
```

You can also copy the .gitignore from this repository into your project so Git leaves out common operating system and editor files.

## Git cheat sheet

| Command | What it does |
| --- | --- |
| git status | Shows which files have changed |
| git add README.md | Stages a file for the next commit |
| git commit -m "message" | Saves the staged changes |
| git switch -c add-notes | Creates a branch and switches to it |
| git merge add-notes | Brings another branch into the current branch |
| git push | Sends your commits to GitHub |

## Contact

Questions or corrections: [admin@cloudtalklab.com](mailto:admin@cloudtalklab.com)

## License

[MIT](LICENSE)
