# CI Runner Operations

CI and Secret Scanning use GitHub-hosted `ubuntu-latest` by default. Keep
`CI_RUNS_ON` unset for public repositories. For a private repository with an
approved self-hosted runner, set the Actions repository variable to a JSON
label or list of labels. For example, on a private repository with the matching
Linux runner:

```bash
gh variable set CI_RUNS_ON --repo {{GITHUB_OWNER}}/{{PROJECT_NAME}} --body '["self-hosted","linux","x64"]'
```

All affected jobs read the variable directly when GitHub schedules them. The
runner must support GitHub Actions, Python setup, and access to GitHub and PyPI.
Secret Scanning's pinned binary targets Linux x64. Release deployment has
separate runner requirements in [Release Workflow](RELEASE_WORKFLOW.md).

Run the workflows on a branch and check the requested labels and runner name
in the job logs. To restore hosted routing, delete the repository variable
and start a new run:

```bash
gh variable delete CI_RUNS_ON --repo {{GITHUB_OWNER}}/{{PROJECT_NAME}}
```

## Use The Docker CI Image Locally

```bash
docker build -t {{PROJECT_NAME}}-ci:test -f infra/ci/Dockerfile .
docker compose -f infra/ci/docker-compose.ci.yml run --rm ci bash
```

Inside the container, run checks equivalent to the native CI commands. Tool and base-image versions can differ because GitHub Actions creates fresh per-job Python environments:

```bash
python3.12 -m pytest {{TEST_DIR}}/ -v --cov={{SOURCE_DIR}}
bandit -r {{SOURCE_DIR}}/ -ll
pip-audit --requirement requirements.txt
```

## Bootstrap Checklist For Persistent Self-Hosted Linux

- install the GitHub Actions runner binary for the host architecture
- register the runner for `https://github.com/{{GITHUB_OWNER}}/{{PROJECT_NAME}}`
- configure the runner as a persistent service
- verify Python setup and dependency installation work
- run CI and Secret Scanning with the repository variable set

## Operational Notes

- If you rename CI jobs, update the required status contexts in `scripts/github/branch-protection-config.json`.
- If you change runner labels, keep `docs/CI_RUNNER.md`, `infra/home-worker/ci_runner_setup.yml`, and `.github/workflows/ci.yml` aligned.
- Keep `.github/workflows/gitleaks.yml` configured through `CI_RUNS_ON` and avoid `sudo`; the runner executes the downloaded binary from its workspace.
- If you change the optional shared toolchain, rebuild the CI image before using it locally or on a persistent runner.
