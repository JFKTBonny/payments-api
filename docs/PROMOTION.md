# Promoting a Change: Dev → UAT → Prod

This guide walks one code change from a feature branch all the way to Prod,
showing which workflow runs at each step, what it does, and what to check
before moving on.

In the examples, `<owner>` is your GitHub user or org **in lowercase**, and
`<repo>` is the repository name. The repository name also has to be the name
of the Helm chart folder (`helm/<repo>/`), because the workflows look up the
chart, the image and the Helm release by that name.

---

## The big picture

```
 feature/my-change ──push──► CI ──success──► CD - Dev (automatic)
                              │
                              └─► image  ghcr.io/<owner>/<repo>:<short-sha>
                                              │
 main / release/x.y.z ──push──► CI ──► image :<short-sha>   (same tag format)
                                              │
                                              ▼
                              CD - UAT  (manual, image_tag = <short-sha>)
                                              │
                                     UAT sign-off
                                              │
                                              ▼
                              CD - Prod (manual, release_tag = x.y.z-release-<short-sha>)
```

**Core idea: build once, promote the same image.** CI builds an image and tags
it with the commit's 7-character SHA. Dev, UAT and Prod all deploy that exact
image. Only the Helm values change between environments:

| | Dev | UAT | Prod |
|---|---|---|---|
| Workflow | `cd_dev.yml` | `cd_uat.yml` | `cd_prod.yml` |
| Trigger | Automatic after CI on `feature/**`, or manual | Manual | Manual |
| Input | `image_tag` (short SHA) | `image_tag` (short SHA) | `release_tag` (`x.y.z-release-<short-sha>`) |
| Values file | `values-dev.yaml` | `values-uat.yaml` | `values-prod.yaml` |
| Namespace | `dev` | `uat` | `prod` |
| Replicas | 1 | 2 | HPA, 3–8 |
| `SPRING_PROFILES_ACTIVE` | `dev` | `uat` | `prod` |
| Notifications | off | on | on |
| Fraud check | off | off | on |
| Database change | off | off | on |

> **Heads-up:** each CD workflow currently creates a throwaway **kind**
> cluster inside the GitHub runner and deletes it when the job ends. A green
> run shows that the image and chart deploy and become healthy, but nothing
> stays running afterwards. To deploy to a real cluster, replace the "Create
> kind cluster" step with your cluster login (kubeconfig secret, `aws eks
> update-kubeconfig`, `az aks get-credentials`, etc.).

---

## Step 1: Develop on a feature branch

```bash
git checkout main
git pull
git checkout -b feature/my-change
# ...edit code...
mvn -B package          # run the tests locally first
git commit -am "Describe the change"
git push -u origin feature/my-change
```

The push to `feature/**` starts **CI**.

## Step 2: CI builds, tests and publishes the image

**Workflow:** `CI` (`.github/workflows/ci.yml`)
**Runs on:** a push to `feature/**`, `release/**` or `main`, or a manual run

| Job | What it does |
|---|---|
| **Build & Test** | JDK 17, then `mvn -B package` (runs the unit tests and builds the JAR) |
| **Validate Helm Chart** | `helm lint`, plus `helm template` with `values-dev.yaml` |
| **Build & Push Image** | Runs only if both jobs above pass. Builds the Dockerfile and pushes to GHCR |

Tags pushed:

- `ghcr.io/<owner>/<repo>:<short-sha>`: **use this one for promotion**
- `ghcr.io/<owner>/<repo>:<full-sha>`
- `ghcr.io/<owner>/<repo>:latest`: only for pushes to `main`

**Check before moving on:**
- All three jobs are green.
- The run summary shows **Build TAG: `abc1234`**. Note that value, because
  every later step needs it.

## Step 3: Dev deploys automatically

**Workflow:** `CD - Dev` (`.github/workflows/cd_dev.yml`)
**Runs on:** completion of CI on a `feature/**` branch (`workflow_run`)

What happens:

1. The job is skipped unless CI **succeeded**.
2. It checks out the exact commit CI built (`head_sha`).
3. It sets the image tag to the first 7 characters of that SHA.
4. It creates the kind cluster `demo-dev` and the `dev` namespace.
5. It runs:
   ```bash
   helm upgrade --install <repo> ./helm/<repo> \
     -f ./helm/<repo>/values-dev.yaml \
     --namespace dev \
     --set image.repository=ghcr.io/<owner>/<repo> \
     --set image.tag=<short-sha> \
     --wait --timeout 90s
   ```
6. It prints the pods, the Deployment, the Service and the replica count.

`--wait` makes the step fail unless the pods pass their readiness probe
(`/actuator/health/readiness`) within 90 seconds.

**Redeploy Dev by hand** (for example to roll back, or to deploy a build from
another branch):
`Actions → CD - Dev → Run workflow → image_tag: <short-sha> → Run workflow`

> Pushes to `main` and `release/**` build an image but do **not** deploy to
> Dev automatically. Only feature branches do.

**Check before moving on:**
- The "Deploy chart to dev" step is green.
- "Show what got deployed" lists 1 pod as `Running` and `1/1` ready.

## Step 4: Merge to main (or cut a release branch)

Open a pull request from `feature/my-change` into `main` and merge it once it
has been reviewed. The push to `main` runs CI again and produces a **new**
short SHA (the merge commit), plus `:latest`.

For a versioned release, create a release branch from `main` instead:

```bash
git checkout main
git pull
git checkout -b release/1.0.0
git push -u origin release/1.0.0
```

CI runs on `release/**` too and publishes `:<short-sha>` for that commit.

**Promote the SHA from `main` or the release branch**, not the feature
branch's SHA, so that UAT and Prod run exactly the code that was merged.

## Step 5: Promote to UAT

**Workflow:** `CD - UAT` (`.github/workflows/cd_uat.yml`)
**Runs on:** manual run only

1. Go to `Actions → CD - UAT → Run workflow`.
2. **Use workflow from:** pick the branch that matches the image (`main` or
   `release/1.0.0`). See the note below for why this matters.
3. **image_tag:** the short SHA from Step 4's CI run, e.g. `abc1234`.
4. Click **Run workflow**.

What happens:

1. It checks that the tag only contains `A-Z a-z 0-9 . _ -`, and fails otherwise.
2. It creates the kind cluster `demo-uat` and the `uat` namespace.
3. It runs `helm upgrade --install` with `values-uat.yaml`: 2 replicas,
   notifications on.
4. It waits up to 90 seconds for both pods to become ready, then prints the
   result.

> **Why "Use workflow from" matters:** the **image** comes from `image_tag`,
> but the **Helm chart and values** come from whichever branch you run the
> workflow from. Run it from the same branch that built the image, so that
> the chart matches the code.

**Check before moving on:**
- 2 pods are `Running`, each `1/1` ready.
- UAT testing and sign-off are done. This is the gate before Prod.

## Step 6: Promote to Prod

**Workflow:** `CD - Prod` (`.github/workflows/cd_prod.yml`)
**Runs on:** manual run only

Prod takes a **release tag** instead of a bare SHA:

```
<version>-release-<short-sha>
   1.0.0 -release- abc1234     →   1.0.0-release-abc1234
```

The version is for people to read. The workflow only uses the last 7
characters (the short SHA) to choose the image. Use the **same SHA that
passed UAT**.

1. Go to `Actions → CD - Prod → Run workflow`.
2. **Use workflow from:** the same branch you used for UAT.
3. **release_tag:** e.g. `1.0.0-release-abc1234`
4. Click **Run workflow**.

What happens:

1. It validates the tag against `^[0-9A-Za-z.]+-release-[0-9a-f]{7}$`, and
   fails with a clear error otherwise.
2. It splits the tag into `version=1.0.0` and `short_sha=abc1234`.
3. It creates the kind cluster `demo-prod` and the `prod` namespace.
4. It runs `helm upgrade --install` with `values-prod.yaml` and
   `image.tag=abc1234`: HPA with 3–8 replicas, all feature flags on.
5. It waits up to **180 seconds** for readiness.
6. **If the deploy fails,** it prints `kubectl describe pods` and recent
   events, so you can spot `ImagePullBackOff`, crash loops or failing probes.
7. It prints the deployed release, the pods, the Deployment, the Service, the
   HPA and the replica count.

> In the kind cluster there is no metrics-server, so the HPA keeps the pod
> count between the minimum and maximum but cannot scale on CPU. On a real
> cluster with metrics-server, it scales between 3 and 8 replicas at 70% CPU.

**Check after deploying:**
- The run summary shows the release tag you entered.
- The HPA lists `MINPODS 3`, `MAXPODS 8`.
- Pods are `Running` and ready.

---

## Rolling back

Rolling back is the same as promoting, with an older SHA. Re-run the CD
workflow for that environment with the last known-good tag:

- Dev / UAT: `image_tag = <previous-short-sha>`
- Prod: `release_tag = <version>-release-<previous-short-sha>`

Every CI build keeps its SHA tags in GHCR, so earlier images stay available.
You can find past tags in earlier CI run summaries, or under the repository's
**Packages** page.

On a long-lived cluster you could also run `helm rollback <repo> -n <env>`,
but re-running the workflow keeps every deploy visible in GitHub Actions.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| CD - Dev didn't run after CI | CI failed, the branch isn't `feature/**`, or `cd_dev.yml` isn't on the default branch yet (`workflow_run` only fires for workflow files on the default branch) | Check the CI result and the branch name. Merge the workflow files to `main` first |
| `ImagePullBackOff` / `ErrImagePull` | The tag was never pushed (the CI publish job didn't run or failed), or there's a typo in the SHA | Find the exact tag in the CI run summary. Make sure the Build & Push Image job is green |
| `Invalid image tag` / `does not match <version>-release-<7-char-sha>` | Bad input format | Use a 7-character lowercase hex SHA, e.g. `1.0.0-release-abc1234` |
| Push to GHCR fails with "repository name must be lowercase" | The owner name has capitals | Already handled: the workflows lowercase `IMAGE_NAME`. Check that the step is still there |
| `Error: path "./helm/<repo>" not found` | The repo was renamed but the chart folder wasn't | Rename `helm/<old>/` to match the GitHub repository name |
| `--wait` times out, pods `CrashLoopBackOff` | The app fails at startup | Read the pod logs in the failure output. Reproduce locally with `docker run` and the same `SPRING_PROFILES_ACTIVE` |
| Readiness probe failing | The app is slow to start or Actuator isn't reachable | Check `/actuator/health/readiness` locally. Raise `initialDelaySeconds` if it's only slow |

---

## Quick reference

```text
1. push feature/x               → CI (test, lint, push :sha) → CD - Dev (auto)
2. PR → main (or release/x.y.z) → CI → note Build TAG <sha>
3. CD - UAT   image_tag   = <sha>                  (run from same branch)
4. UAT sign-off
5. CD - Prod  release_tag = <version>-release-<sha> (same sha as UAT)
6. Roll back = re-run step 3 or 5 with an older sha
```
