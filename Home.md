# Week 7 Lab: Continuous Delivery from Git

## What you'll be able to do after this lab

- Explain the difference between continuous integration, continuous delivery, and continuous deployment
- Explain why GitHub's machines cannot reach a cluster inside your VM, and how a pull-based deploy gets around that without opening your VM to anyone
- Explain why a self-hosted runner does not belong on a public repository
- Write a GitHub Actions workflow that runs on every push to `master`, and a script that deploys only when that workflow passed
- Schedule the script with cron so a merged pull request reaches your cluster on its own, and explain what happens when your VM is off
- Watch a red check stop a bad change from reaching your cluster, and a guard stop a deploy from a folder in the wrong state
- Roll a deployment back with `git revert`, and say what a rollback does and does not undo

Last week's workflow checks a change, and then you still carry that change into the cluster by hand. This week removes the hand. A merged pull request will be checked again by GitHub, and once that check passes it will reach your cluster on its own. Prometheus is included: so far it was installed by a command you typed once, and from now on its settings live in Git and the deploy applies them.

There is one catch, and it is the first gap from Week 6. The machines GitHub runs your workflows on are on the internet, and your cluster is inside a VM that accepts no connections from outside. Part 1 explains how this lab gets around that. Your repository stays public the whole time.

---

## Quick Reference: Terms You'll See in This Lab

| Term | What it means |
| --- | --- |
| **CI/CD** | Continuous integration and continuous delivery or deployment: checking every change automatically, then carrying the ones that pass to the place they run. |
| **Continuous delivery** | Every change that passes its checks is ready to deploy, and a person decides when. |
| **Continuous deployment** | Every change that passes its checks is deployed automatically. This week's setup works this way. |
| **Push-based deploy** | A machine somewhere else connects to your system and pushes the change onto it. |
| **Pull-based deploy** | Your system asks the repository whether anything is new, and pulls the change onto itself. |
| **Gate** | A check that must pass before a change goes any further. This week's gate is a workflow, and the deploy script waits for its result. |
| **Cron** | The Linux scheduler. A line in your crontab says when to run a command. |
| **Working copy** | The folder on your VM where your repository is checked out. Your Week 5 state file and variable values live in it. |
| **Guard** | A check at the start of a deploy that stops it before it can do harm. |
| **Idempotent** | Safe to run again. Running it twice leaves the same result as running it once. `tofu apply` and `helm upgrade --install` both are. |
| **Rollback** | Putting a previous version back. This week you do it by committing the reverse of a change. |

---

## Before You Begin

Pick up where Week 6 left off. SSH or reconnect through VS Code, then confirm the stack from the last two weeks is running:

```
kubectl get pods
kubectl get pods --namespace monitoring
```

`web` and `db` should be `Running`, and so should the three Prometheus pods. If Prometheus is gone, go back to Week 6 Part 6.

The deploy will update your repository folder by itself, so start from a clean one. From your repo root:

```
cd ~/inet4031-<your-username>
git checkout master
git pull origin master
git status
```

`git status` should end with `nothing to commit, working tree clean`. If `week-5/web.tf` shows as modified, you left a test change in it from Week 6, so run `git restore week-5/web.tf` and then `cd week-5 && tofu apply && cd ..`.

The deploy script will use your `gh` login to read results from GitHub, and cron has to be running:

```
gh auth status
systemctl is-active cron
crontab -l
```

`gh auth status` should say you are logged in to github.com, and if it does not, run `gh auth login` as in Week 3. The second command should print `active`, and the third should print `no crontab for <your-username>`, which is a normal answer. If cron is missing or inactive, install it and check again:

```
sudo apt install cron -y
sudo systemctl enable --now cron
```

Create a new Google Doc for Week 7, same as previous weeks.

> **Discussion Q1:** Last week you merged a pull request, and if the change mattered you then ran commands by hand to put it on the cluster. List every step you have to remember between "merged" and "running" for the web app, and mark which ones could be forgotten without anyone noticing.

---

## Part 1: From CI to CD

CI/CD is two ideas joined by a slash. The CI half is what you built last week: every change is checked automatically before anyone relies on it. The CD half is what happens after the check passes, and it has two common meanings:

- **Continuous delivery** means every change that passes is ready to go out, and a person presses the button.
- **Continuous deployment** means every change that passes goes out automatically.

Yours will be the second kind. A pull request is merged, GitHub checks the merged result, and within a few minutes the cluster matches it. You can still start a deploy by hand, which you will do in Part 5.

Week 6 Discussion Q2 asked what would have to change before CI could safely run `apply` against your cluster. Two of the likely answers were that the runner has to be able to reach the cluster, and that it would need credentials. This week deals with both.

The obstacle is reachability. A workflow normally runs on a machine GitHub provides, and that machine has to connect to whatever it deploys to. Your cluster sits inside a VM behind NAT, which accepts nothing from outside. There are three ways around that:

- **A self-hosted runner.** You install GitHub's runner program on your own VM, and workflows run there. It works, and GitHub advises against it on public repositories. Anyone can fork a public repository and open a pull request, and a workflow in that pull request can ask for your runner, which would run a stranger's code on your VM as you. Your repository has been public since Week 3 and is your portfolio, so making it private would cost you that.
- **A tunnel.** You expose the cluster's API to the internet so GitHub's machines can connect in. It needs another service, and it puts your cluster's control interface on the public internet behind a single credential.
- **A pull-based deploy.** Your VM connects out to GitHub on a schedule and asks "is there anything new on `master`?" If there is, it applies it. GitHub never connects in, and nothing in your repository can start a program on your VM. This is what you will build.

The pull-based idea is the same one that tools like Argo CD and Flux use inside a cluster. Yours is a small script and a cron line, because those tools are too heavy for your VM.

GitHub Actions still has a job to do. Its machines are thrown away after every run, they carry a read-only token and no secrets, and standard runners are free on public repositories, so workflows that only check things are safe there. This week you add a second workflow, the **deploy gate**, that checks every commit that lands on `master`. Your VM will ask GitHub whether the gate passed for the exact commit it is about to deploy, and it will not deploy until the answer is yes.

> **Discussion Q2:** Real teams use both push-based and pull-based deploys. Name one advantage and one risk of the pull-based approach you are building, compared with a pipeline that pushes to the target. Then say where a push from GitHub Actions makes more sense than a pull.

---

## Part 2: Check What Your Public Repo Exposes

In Week 3 you created your repository as public, and Discussion Q2 asked about the tradeoff. A public repository has one property this lab relies on: your VM can fetch it without logging in. It has one cost: anyone can read it, copy it, and open a pull request. They cannot merge anything or push to your branches, so nothing they do can change what your VM deploys. What they can do is read everything you ever committed, so check what is there. From your repo root:

```
cd ~/inet4031-<your-username>
git ls-files | grep -E 'tfvars|tfstate|\.env$' || echo "no sensitive files tracked"
git log --all --oneline -- '*.tfvars' '*.tfstate'
```

The first command should print `no sensitive files tracked`. The second should print nothing. It lists any commit that ever touched a variables or state file, and deleting a file in a later commit does not remove it from history, so a leaked file shows up here even if it is gone from the latest version. The `.gitignore` rules you added in Weeks 3 to 5 should have kept both clean.

If either command prints a file or a commit, go into your repository through GitHub's website and remove it manually from your repository.

**Take a screenshot of the output of both commands, and add it to your Google Doc.**

> **Discussion Q3:** Your repository is public and your VM deploys from it. What can a stranger do to it, what can they not do, and what would have to happen before a stranger's change reached your cluster?

---

## Part 3: Write the Deploy Gate

The gate is a workflow that runs on GitHub's machines every time a commit lands on `master`. It has two jobs that run side by side: one repeats last week's OpenTofu checks, and the other renders the Prometheus chart with your values file, which catches a broken `prometheus-values.yaml` before it reaches your cluster.

You create this file yourself. From your repo root, make the empty file so it lands in the right place:

```
cd ~/inet4031-<your-username>
touch .github/workflows/deploy-gate.yml
```

Open `.github/workflows/deploy-gate.yml` in VS Code (`code .github/workflows/deploy-gate.yml` from the VS Code terminal, or File, Open File), paste in the following, and save. Paste it rather than typing it, because YAML cares about every space of indentation.

```
name: Deploy gate

on:
  push:
    branches:
      - master

permissions:
  contents: read

jobs:
  tofu:
    name: tofu fmt and validate
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: week-5
    steps:
      - name: Check out the repository
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Install OpenTofu
        uses: opentofu/setup-opentofu@a1320f892987e89d278cc92dc5adc984fb93aca4 # v2.0.2
        with:
          tofu_version: 1.12.5
          tofu_wrapper: false

      - name: Check formatting
        run: tofu fmt -check -diff

      - name: Initialize
        run: tofu init -input=false

      - name: Validate
        run: tofu validate

  helm:
    name: render the Prometheus chart
    runs-on: ubuntu-latest
    steps:
      - name: Check out the repository
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Add the chart repository
        run: |
          helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
          helm repo update prometheus-community

      - name: Render the chart with your values
        run: |
          helm template prometheus prometheus-community/prometheus \
            --version 29.35.0 \
            --namespace monitoring \
            --values week-6/prometheus-values.yaml > /dev/null
```

Check that you now have two workflows:

```
ls -la .github/workflows/
```

You should see `opentofu-checks.yml` from Week 6 and `deploy-gate.yml`. What each part does:

- **`on: push` with `branches: master`.** The workflow starts when a commit lands on `master`, which is what a merged pull request is. Last week's workflow starts on pull requests instead, and has a `paths` filter. This one has none, because the VM needs a result for every commit it might deploy, including a README-only one.
- **`permissions: contents: read`** is the same read-only token as last week. These jobs never need to write to GitHub.
- **Two jobs under `jobs:`.** Jobs run in parallel on separate fresh machines, and the workflow only counts as passed when both pass. The first, `tofu`, is last week's check on `week-5/`. The second, `helm`, runs on a machine that already has Helm installed, adds the chart repository, and runs `helm template`, which renders every Kubernetes object the chart would create from your values file, without needing a cluster. The output goes to `/dev/null` because only the success or failure matters.
- **The pinned actions and `tofu_version`** are the same ones as last week, for the same reason.
- **No secrets anywhere.** Nothing here needs your variables file, your state or your kubeconfig, which never leave your VM.

> **Discussion Q4:** Last week's check runs on pull requests, and the gate runs on pushes to `master`. Both run `tofu fmt` and `tofu validate`. What does each one protect against that the other cannot?

---

## Part 4: Write the Deploy Script

Now the part that runs on your VM. From your repo root, make the folder and the empty file, and mark it executable the same way you did for `pq.sh`:

```
cd ~/inet4031-<your-username>
mkdir -p week-7
touch week-7/deploy.sh
chmod +x week-7/deploy.sh
```

Open `week-7/deploy.sh` in VS Code (`code week-7/deploy.sh` from the VS Code terminal, or File, Open File), paste in the following, and save:

```
#!/usr/bin/env bash
# Pull-based deploy. If origin/master has a commit this VM has not deployed yet,
# and the deploy gate on GitHub passed for that exact commit, bring this folder
# up to date and apply it to the cluster. Safe to run by hand or from cron.
# Usage: ./week-7/deploy.sh

set -eu

# Same PATH and settings whether you run it by hand or cron runs it.
export PATH="/usr/local/bin:/usr/bin:/bin:$PATH"
export KUBECONFIG="${KUBECONFIG:-$HOME/.kube/config}"
export GIT_TERMINAL_PROMPT=0
export GH_PROMPT_DISABLED=1
export GH_NO_UPDATE_NOTIFIER=1
export TF_IN_AUTOMATION=1

REPO="$(cd "$(dirname "$0")/.." && pwd)"
STATE="$HOME/.deployed-commit"
cd "$REPO"

log() { echo "$(date '+%Y-%m-%d %H:%M:%S') $*"; }
trap 'log "FAILED. Nothing was recorded, so the next run tries again."' ERR

# Take turns: only one deploy at a time.
exec 9>"$HOME/.deploy.lock"
if ! flock -n 9; then
  log "another deploy is running, skipping"
  exit 0
fi

# Is there anything new? A VM that just booted may not have a network yet.
if ! git fetch --quiet origin master; then
  log "WAITING: could not reach GitHub"
  exit 0
fi
NEW="$(git rev-parse origin/master)"
OLD="$(cat "$STATE" 2>/dev/null || true)"

if [ "$NEW" = "$OLD" ]; then
  log "up to date at ${NEW:0:7}"
  exit 0
fi

log "new commit ${NEW:0:7} on origin/master"

# The gate: did the Deploy gate workflow pass for exactly this commit?
if ! gate="$(gh api "repos/{owner}/{repo}/actions/workflows/deploy-gate.yml/runs?head_sha=$NEW" \
    --jq '(.workflow_runs[0] // empty) | "\(.status) \(.conclusion)"')"; then
  log "WAITING: could not read the gate result (no network, or gh is not logged in)"
  exit 0
fi
case "$gate" in
  "completed success")
    log "the gate passed" ;;
  "")
    log "WAITING: the gate has not started for ${NEW:0:7}"
    exit 0 ;;
  "completed "*)
    log "BLOCKED: the gate finished as ${gate#completed } for ${NEW:0:7}. A new commit that passes, or a re-run on GitHub, unblocks it."
    exit 1 ;;
  *)
    log "WAITING: the gate is still running ($gate)"
    exit 0 ;;
esac

# A VM that was just booted may not have its cluster up yet.
if ! kubectl get nodes >/dev/null 2>&1; then
  log "WAITING: the cluster is not answering yet (is k3s running?)"
  exit 0
fi

# The guard: refuse to deploy from a folder in the wrong state.
branch="$(git rev-parse --abbrev-ref HEAD)"
if [ "$branch" != "master" ]; then
  log "SKIPPED: this folder is on '$branch', not master"
  exit 1
fi

if [ -n "$(git status --porcelain --untracked-files=no)" ]; then
  log "SKIPPED: tracked files have uncommitted changes"
  git status --short --untracked-files=no
  exit 1
fi

if ! git merge --ff-only --quiet origin/master || [ "$(git rev-parse HEAD)" != "$NEW" ]; then
  log "SKIPPED: this folder has commits that are not on origin/master"
  exit 1
fi

log "deploying ${NEW:0:7}"

log "step 1 of 2: tofu apply in week-5"
(cd week-5 && tofu init -input=false && tofu apply -auto-approve -input=false -lock-timeout=60s)

log "step 2 of 2: helm upgrade for prometheus"
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts --force-update
helm repo update prometheus-community
helm upgrade --install prometheus prometheus-community/prometheus \
  --version 29.35.0 \
  --namespace monitoring \
  --create-namespace \
  --values week-6/prometheus-values.yaml \
  --wait \
  --rollback-on-failure \
  --timeout 5m

echo "$NEW" > "$STATE"
log "deployed ${NEW:0:7}"
```

Check it for typos in the shell syntax, without running it:

```
bash -n week-7/deploy.sh
```

Nothing printed means the syntax is fine. What each part does:

- **`set -eu`** stops the script at the first command that fails, and at the first variable that was never set. A deploy that keeps going after an error does more harm than one that stops.
- **The `export` lines** fix the environment the script runs in. Cron does not read your `~/.bashrc`, where Week 4 had you put `KUBECONFIG`, so the script sets its own `PATH` and kubeconfig. That also means it behaves the same when you run it by hand, so a problem shows up while you are watching.
- **`REPO`** is worked out from where the script itself lives, so the script never needs your username typed into it.
- **`STATE`** is a file in your home folder that holds the last commit this script deployed successfully. It is written at the very end, so a failed deploy is not recorded and the next run tries again.
- **`trap ... ERR`** prints `FAILED` when anything goes wrong, so the end of the log always tells you the outcome.
- **The lock (`flock`)** makes deploys take turns. If you run the script by hand while cron is already running it, the second one skips instead of fighting the first over the state file.
- **`git fetch`** downloads what is new on GitHub without touching your files. If it cannot reach GitHub, the script says `WAITING` and tries again next time, which is what you want right after your VM boots and before its network is up. The script then compares the newest commit on `origin/master` with the one in `STATE`, and if they match it prints `up to date` and stops.
- **The gate check** uses `gh api` to ask GitHub for the newest `Deploy gate` run for exactly this commit, and reads its status and result. Passed means carry on. Not started or still running means `WAITING`, and the next run asks again. Finished any other way means `BLOCKED`, and nothing is deployed. The call uses the `gh` login from Week 3, which also gives you a larger request allowance than an anonymous call would.
- **The cluster check** runs `kubectl get nodes`. A freshly booted VM can have cron running before k3s has finished starting, and this turns that case into `WAITING` instead of `FAILED`.
- **The guard** is the next three checks. It refuses to continue if the folder is on a branch other than `master`, if a tracked file has uncommitted changes, or if the folder has commits that are not on GitHub. Each refusal prints `SKIPPED` and the reason. Only then does the script move your folder forward with `git merge --ff-only`.
- **Step 1** runs `tofu apply` in `week-5/`, where your state file and variable values live. `-auto-approve` is there because nobody is at the keyboard to type `yes`. `-input=false` makes it fail instead of waiting for an answer.
- **Step 2** installs or upgrades Prometheus from the values file in your repository. `helm upgrade --install` installs the release if it is missing and upgrades it if it exists, so the same command works every time. `--wait` makes it wait until the pods are ready, and `--rollback-on-failure` puts the previous release back if they never are.

Notice what the script does not contain: no password, no token, and nothing that GitHub can send to it. It only reads from GitHub, and the only thing it applies is a commit from your own repository's `master` branch.

---

## Part 5: Ship Both and Run It Once

Add the gate and the script through one pull request, like every other change. From your repo root:

```
cd ~/inet4031-<your-username>
git checkout master
git pull origin master
git checkout -b add-deploy-pipeline
git add .github/workflows/deploy-gate.yml week-7/deploy.sh
git status
```

`git add` should print nothing, and `git status` should list exactly two files under `Changes to be committed`. Then:

```
git commit -m "ci: add deploy gate and pull-based deploy script"
git push origin add-deploy-pipeline
gh pr create --fill
gh pr checks
```

The last command should report `no checks reported`. That is correct: last week's check only runs for changes under `week-5/`, and the gate only runs on a push to `master`. Review the diff yourself, then merge and bring your folder up to date:

```
gh pr merge --merge --delete-branch
git checkout master
git pull origin master
ls -l week-7/deploy.sh
```

The `ls` line should start with `-rwxr-xr-x`. Merging was a push to `master`, so the gate has started. Wait ten seconds, then find the run, copy its number from the `ID` column, and watch it:

```
gh run list --workflow deploy-gate.yml --limit 1
gh run watch <run-id> --exit-status
```

If the list is empty, wait a little and list again. The watch shows both jobs and ends with a check mark. Then look at the finished run:

```
gh run view <run-id>
```

**Take a screenshot of the output of `gh run view <run-id>`, showing both jobs passing, and add it to your Google Doc.**

> **⚠️ If a job fails,** run `gh run view <run-id> --log-failed` and read the end of the log. A failure at `Initialize` means the provider lock file is missing a platform, so go back to Week 6 Part 2 Step 2. A failure while adding the chart repository is usually the network, and `gh run rerun <run-id> --failed` tries again.

The gate has passed for your current `master`, so run the script by hand, once, and watch it work. Nothing has been deployed by it yet, so it treats your current `master` as new:

```
./week-7/deploy.sh
```

It prints a line for each stage, then the output of `tofu` and `helm`. Nothing needs to change on the cluster this time, so `tofu apply` finds nothing to do, and Helm replaces the Prometheus release with an identical one. Helm waits for the pods, so this can take a minute or two. The last line should say `deployed` followed by a short commit ID. Then check that the script recorded it:

```
cat ~/.deployed-commit
git rev-parse HEAD
```

Both should print the same commit.

**Take a screenshot of the script's output ending in `deployed`, and add it to your Google Doc.**

> **⚠️ If the output ends in `FAILED`,** read the lines above it. `tofu: command not found` or `helm: command not found` means the tool is not in a folder the script searches, so tell your TA. `WAITING: could not read the gate result` means `gh` could not answer, so check `gh auth status`. `SKIPPED` followed by a reason means the guard stopped it, and the reason says what to fix. Run the script again after fixing the cause.

---

## Part 6: Put It on a Schedule

Cron runs a command on a timetable. Your VM will not run around the clock, though. You will shut it down between sessions, and one day you will delete it. Two things follow from that, and the script was written with both in mind:

- **A missed tick costs nothing.** The script does not rely on being told about a change. Each time it runs, it compares what GitHub has with its own record of what it last deployed. If your VM was off for a weekend, the first run after it boots finds the difference and deploys. Right after a boot the network or k3s may not be ready yet, and the script then says `WAITING` and tries again two minutes later.
- **The schedule lives on the VM, not in your repository.** A new VM starts without it. Part 10 puts the command in your README so you can rebuild it.

This command adds one line to your crontab, using the real path of your script, so there is nothing to edit. Run it **once**, because running it twice adds a second line:

```
cd ~/inet4031-<your-username>
( crontab -l 2>/dev/null; echo "*/2 * * * * $PWD/week-7/deploy.sh >> $HOME/deploy.log 2>&1" ) | crontab -
crontab -l
```

`crontab -l` should show one line that starts with `*/2 * * * *`. The five fields are minute, hour, day of month, month and day of week, and `*/2` in the first one means every second minute. The rest of the line runs your script and appends everything it prints to `~/deploy.log`.

Wait two or three minutes, then watch the log:

```
tail -f ~/deploy.log
```

You should see a line like `up to date at 1a2b3c4` about every two minutes. Press `Ctrl+C` to stop watching. Each of those lines is your VM contacting GitHub, finding nothing new, and stopping. GitHub never contacted your VM.

**Take a screenshot of the output of `crontab -l` followed by `tail -n 5 ~/deploy.log`, and add it to your Google Doc.**

> **⚠️ If the log is still empty after four minutes,** run `crontab -l` and check that the line is there, then run `systemctl is-active cron`. If the line is there and cron is `active`, tell your TA.

> **Discussion Q5:** Your VM will be off for long stretches, and at the end of the course you will delete it. First, say what the cron job does on the first run after a long shutdown, and why the script does not need to know it missed anything. Then say which parts of this lab survive in your repository when the VM is deleted, and which parts you would have to rebuild on a new one.

---

## Part 7: Ship Two Changes

Now use the pipeline the way it is meant to be used. One pull request will change the app and the monitoring settings at the same time, and you will watch the gate and then the deploy without typing a deploy command. From your repo root:

```
cd ~/inet4031-<your-username>
git checkout master
git status
grep -n replicas week-5/web.tf
kubectl get pods
```

`git status` should say the working tree is clean. The `grep` and `kubectl` lines show how many replicas `web` has right now, so write that number down, because Part 11 puts you back to it. Then make the two changes. The first `sed` sets `web` to three replicas whatever the number was before:

```
git checkout -b scale-and-retention
sed -i -E 's/replicas = [0-9]+/replicas = 3/' week-5/web.tf
sed -i 's/retention: 2d/retention: 3d/' week-6/prometheus-values.yaml
git diff
```

`git diff` should show exactly two changed lines, one in each file. If it shows only the Prometheus line, your `web` was already at three replicas, so tell your TA before going on. Commit it and open the pull request:

```
git add week-5/web.tf week-6/prometheus-values.yaml
git commit -m "feat: three web replicas and three days of retention"
git push origin scale-and-retention
gh pr create --fill
gh pr checks --watch
```

This pull request changes `week-5/`, so last week's check runs. Wait for it to pass. Merge it, and put your folder back on `master`, because the deploy refuses to run from any other branch:

```
gh pr merge --merge --delete-branch
git checkout master
```

If Git says `Already on 'master'`, that is fine. You do not need to run `git pull`, because the deploy script updates this folder itself. Now watch the log:

```
tail -f ~/deploy.log
```

The merge started the gate, which takes a minute or two. Until it finishes, each run of the script reports `WAITING` and says the gate has not started or is still running. Then you should see `the gate passed`, `deploying`, the two steps, and finally `deployed`. Press `Ctrl+C`. If you would rather not wait for the next tick, run `./week-7/deploy.sh` by hand once the gate has finished, which does exactly what cron does.

This time `tofu apply` has something to do, and the Prometheus step replaces the server pod, so both take a little longer. When it says `deployed`, check the result:

```
grep -E 'WAITING|gate|deployed' ~/deploy.log | tail -n 8
kubectl get pods
helm get values prometheus --namespace monitoring | grep retention
```

The log lines should show the waiting, the gate passing and the deploy. There should be three `web` pods, all `Running`, and the last command should show `retention: 3d`.

**Take a screenshot of the output of all three commands, and add it to your Google Doc.**

You changed two numbers in files in Git, and a few minutes later the cluster matched them. Nobody typed a deploy command. Notice also that Prometheus forgot everything it had recorded: its pod was replaced, and Week 6 gave it temporary storage.

---

## Part 8: Make It Fail Safely

A deploy that works is half the job. The other half is a deploy that stops when something is wrong. You have two safety checks to test, one on GitHub and one on your VM. Do them in this order, because the gate check comes first in the script.

### Step 1: The guard

Make an uncommitted edit to a tracked file, the kind of thing that happens when you edit on the VM and forget. Then delete the record of the last deploy, which makes the script think there is something new to deploy:

```
cd ~/inet4031-<your-username>
git checkout master
echo '# local edit' >> week-5/web.tf
git status --short
rm ~/.deployed-commit
./week-7/deploy.sh
```

`git status --short` should show ` M week-5/web.tf`. The script should print `SKIPPED: tracked files have uncommitted changes`, followed by the name of the file, and stop.

**Take a screenshot of the output of `./week-7/deploy.sh`, showing the `SKIPPED` message, and add it to your Google Doc.**

The guard stopped the deploy before it pulled or applied anything. Now fix the cause and run it again:

```
git restore week-5/web.tf
git status
./week-7/deploy.sh
```

`git status` should be clean, and this time the script should run all the way to `deployed`.

> **Discussion Q6:** The guard refused to deploy from a folder with local edits. What could have gone wrong if it had not checked, and what does that tell you about deploying from a folder you also work in?

### Step 2: The gate

Now break something on GitHub. This is the same badly formatted file you used in Week 6, so you already know it fails the check:

```
git checkout -b break-the-gate
printf 'locals {\n    example   =   "formatting test"\n}\n' > week-5/format-test.tf
git add week-5/format-test.tf
git commit -m "test: add a badly formatted file"
git push origin break-the-gate
gh pr create --fill
gh pr checks --watch
```

Last week's check fails, as it did then. Nothing forces you to respect a red check, which is what Week 6 Q4 was about. Merge it anyway, and put your folder back on `master`:

```
gh pr merge --merge --delete-branch
git checkout master
```

The merge started the gate, and the gate will fail at the formatting step. Find the run and watch it:

```
gh run list --workflow deploy-gate.yml --limit 1
gh run watch <run-id> --exit-status
```

The watch ends with an X, and that is the right result. Now see what your VM does about it. Wait for the next tick, or run the script by hand:

```
./week-7/deploy.sh
```

It should print `BLOCKED: the gate finished as failure`, and exit. Your cluster was never touched, and your folder was never updated, so the bad file is not on your VM. Cron will print the same line every two minutes until something changes.

```
gh run list --workflow deploy-gate.yml --limit 3
grep BLOCKED ~/deploy.log | tail -n 3
kubectl get pods
```

You should see the failed run at the top of the list, one or more `BLOCKED` lines (they appear once cron has had a turn), and the same three `web` pods as before.

**Take a screenshot of the output of all three commands, and add it to your Google Doc.**

> **Discussion Q7:** The bad file was merged, and it still never reached your cluster. What stopped it, and how is that different from stopping the merge itself, as Week 6 Q4 asked? Name one kind of bad change the gate would not catch.

---

## Part 9: Roll Back

Your `master` is now red, and the deploy will stay blocked until a newer commit passes the gate. You also still have three replicas and three days of retention that were only there to show that the deploy works. One pull request can fix both: a new commit that reverses the bad merge and the two changes. The history keeps everything, and the deploy applies the result like any other change.

From your repo root, make sure you are on `master` and bring it up to date. The deploy script left your folder alone while the gate was red, so it does not have the bad merge yet:

```
cd ~/inet4031-<your-username>
git checkout master
git pull origin master
git status
git log --oneline --merges -3
```

The top merge should be `break-the-gate`, and the one under it should be `scale-and-retention`. If they are not, stop and work out why before you revert anything. Then:

```
git checkout -b roll-back-and-document
git revert -m 1 --no-edit $(git log --merges -2 --format=%H)
git log --oneline -3
```

`git log` should now show two commits that begin `Revert "Merge pull request`. A merge commit has two parents, and `-m 1` tells Git to undo the changes relative to the first one, which is `master` as it was before that merge. Part 11 sends this branch through a pull request, so nothing is deployed yet.

> **Discussion Q8:** Reverting will put `replicas` and `retention` back and remove the bad file. What will it not undo? Think about the database, and about Prometheus's history.

> **Discussion Q9:** This setup deploys from a folder on one VM, using a state file and variable values that live on that VM. Name two things a team of four would change before trusting it, and say what each one would fix.

### Security checkpoint

**Covered:**

- The repository stays public, and nothing in it can start a program on your VM. A stranger can fork it and open a pull request, and nothing deploys until you merge
- The VM connects out to GitHub and nothing connects in, so there is no new open port, no tunnel and no runner
- Both workflows run on GitHub's own machines with a read-only token and no secrets, and no workflow runs on your VM
- The deploy waits for the gate, so a commit that fails its checks is not applied, as Part 8 showed
- No credentials are stored in GitHub. The kubeconfig, the variable values and the state file never leave the VM
- Part 2 checked that the public repository, including its history, holds no variable or state files
- The guard refuses to deploy from a folder that is on the wrong branch, has local edits, or has commits GitHub does not
- Deploys take turns, a failed deploy is recorded as failed and tried again, and a VM that is off or half booted waits instead of failing

**Not covered, worth knowing about:** the cron job runs as your own user, so anything that gets a commit onto `master` and past the gate runs commands as you within a few minutes. That includes someone who steals your GitHub login, and anyone you add as a collaborator, because a collaborator can push to `master` unless something stops them. The script reads the gate result with your `gh` login, so it can reach that token, as anything running as you can. The gate only advises: nothing stops a red pull request from being merged, and it only catches what its checks look for, so a valid change that is wrong, such as zero replicas, passes. Nothing asks a person before `tofu apply -auto-approve` runs. The script runs from a folder you also edit, with state and secrets on one VM. The Prometheus chart is pinned to a version, but nothing checks that what the chart repository serves is what you expect. Nothing watches the script or the crontab for changes.

---

## Part 10: Document What You Built

You are still on the `roll-back-and-document` branch. Create `week-7/README.md`:

```
cd ~/inet4031-<your-username>
git branch --show-current
touch week-7/README.md
```

The first command should print `roll-back-and-document`. Open `week-7/README.md` in VS Code, paste in the following, and save:

````
# Week 7, Continuous Delivery

## What this does
- `.github/workflows/deploy-gate.yml` runs on every push to `master`, on GitHub's machines. One job checks the OpenTofu files in `week-5/`, and the other renders the Prometheus chart with `week-6/prometheus-values.yaml`.
- `week-7/deploy.sh` checks GitHub for a new commit on `master`. If the gate passed for that commit, it runs `tofu apply` for the app and `helm upgrade --install` for Prometheus.
- A cron job runs the script every two minutes. The VM connects out to GitHub, and GitHub never connects in. If the VM was off, the first run after it boots catches up.
- A guard at the start of every deploy refuses to continue if the working copy is not on `master`, has uncommitted changes to tracked files, or has commits that are not on GitHub.
- The repository is public, and no workflow in it runs on the VM.

## Requirements
- The Week 5 app and the Week 6 Prometheus running on k3s
- `tofu`, `helm`, `kubectl` and `gh` (logged in) on the VM
- The cron service running, and a cron line for `week-7/deploy.sh` (see below)

## Deploy
Merge a pull request, wait for the gate, and wait up to two minutes. To deploy right away:
```
./week-7/deploy.sh
```

## Roll back
Revert the merge commit, open a pull request with the revert, and merge it:
```
git revert -m 1 <merge-commit>
```

## Check on it
```
crontab -l
tail -n 20 ~/deploy.log
gh run list --workflow deploy-gate.yml --limit 3
```

## Rebuild on a fresh VM
The cron line, the record of the last deploy and `week-5/terraform.tfvars` live on the VM, not in this repository. On a new VM:
1. Install k3s, OpenTofu, Helm and `gh` as in Weeks 3 to 6, and run `gh auth login`.
2. Clone this repository, copy `week-5/terraform.tfvars.example` to `week-5/terraform.tfvars`, and fill in real values.
3. Import the `week-4-web` image into k3s as in Week 4.
4. Run `./week-7/deploy.sh`. A new VM has no record of a previous deploy, so it deploys the current `master`.
5. From the repository root, add the schedule:
```
( crontab -l 2>/dev/null; echo "*/2 * * * * $PWD/week-7/deploy.sh >> $HOME/deploy.log 2>&1" ) | crontab -
```

## Known limitations
The deploy runs from a folder that I also edit, and the state file and variable values live on this one VM. Nothing asks a person before `tofu apply` runs, and the gate only catches what its checks look for. The job runs as my own user, so anything that gets a commit onto `master` and past the gate runs commands as me.
````

---

## Part 11: Branch, Commit, and Open a Pull Request

Same workflow as the last four weeks. Run the blocks one at a time and check each result. From your repo root:

```
cd ~/inet4031-<your-username>
git add week-7/README.md
git status
```

`git status` should list exactly one file under `Changes to be committed`, `week-7/README.md`. The reverts are already committed on this branch. Then:

```
git commit -m "docs: add week 7 README"
git push origin roll-back-and-document
gh pr create --fill
gh pr checks --watch
```

The reverts change `week-5/web.tf`, so last week's check runs, and it should pass. Review the diff yourself, then merge, put your folder back on `master`, and watch the log until it says `deployed`:

```
gh pr merge --merge --delete-branch
git checkout master
tail -f ~/deploy.log
```

The merge starts the gate, so expect a few `WAITING` lines first. This is the commit that clears the `BLOCKED` state, because it is a new commit that passes. When it says `deployed`, press `Ctrl+C` and check that everything is back:

```
kubectl get pods
helm get values prometheus --namespace monitoring | grep retention
ls week-5/format-test.tf
```

You should see the same number of `web` pods you wrote down in Part 7, `retention: 2d`, and `No such file or directory` for the formatting test file.

**Take a screenshot of the output of all three commands, and add it to your Google Doc.**

**Take a screenshot of your merged pull request on GitHub, and add it to your Google Doc.**

### Removing the schedule (later, not now)

If you keep your VM but no longer want automatic deploys, run `crontab -e` and delete the line that ends in `deploy.sh >> ... 2>&1`. The script and the gate can stay in your repository.

---

## Deliverables

Screenshots showing:

1. The output of the two public-repository checks from Part 2
2. `gh run view <run-id>` for the first run of the deploy gate, with both jobs passing
3. The first run of `./week-7/deploy.sh` ending in `deployed`
4. `crontab -l` followed by the last lines of `~/deploy.log`, showing `up to date`
5. The log lines, `kubectl get pods` with three `web` pods, and `retention: 3d`, after the two changes
6. The `SKIPPED` message from the guard test
7. The failed gate run, the `BLOCKED` log lines, and `kubectl get pods`, from the gate test
8. `kubectl get pods` with your original number of `web` pods, `retention: 2d`, and the missing test file, after the rollback
9. Your merged pull request for the rollback and the README

Files that should exist in your repo:

- `.github/workflows/deploy-gate.yml`
- `week-7/deploy.sh`
- `week-7/README.md`

Things that should **not** appear anywhere in your repo's latest `master`:

- `week-5/terraform.tfvars`, any `.tfstate` file, or `week-5/.terraform/` (your `.gitignore` from Week 5 still covers these)
- `week-5/format-test.tf`
- A `week-5/web.tf` with `replicas = 3`, or a `week-6/prometheus-values.yaml` with `retention: 3d`

Leave the cron job and your stack running when you finish, and shut the VM down whenever you like, because cron picks up again when it boots. You do not need to uninstall anything.

Plus answers to all nine discussion questions above, submitted in your Google Doc via Canvas.

---

## Preparing for Next Week

You now have a delivery loop: a merged pull request is checked again by GitHub, and once it passes it reaches your cluster without anyone typing commands. A red check or a folder in the wrong state stops it before it can do harm. Your repository stayed public the whole time, because nothing outside your VM can start a deploy. Three weaknesses are visible from here, and Discussion Q9 asks about them. The deploy runs from a folder you also edit, the state and the variable values live on one VM, and nothing asks a person before `apply` runs. There is a fourth one as well. The job runs as your own user, so whatever gets past the gate can run commands as you.

Next week turns to security hardening and shift left. Hardening means reducing what an attacker could do on a system, by removing what it does not need and locking down what remains. Shift left means moving security checks earlier in the path from an idea to a running system, so a problem is found while it is still cheap to fix, such as in a pull request instead of on the cluster. The gate you wrote this week is a natural place to start. You will apply both ideas to your own VM and to the delivery loop you built this week. Keep this week's gate, script, cron job and stack in place, because next week builds on all four.
