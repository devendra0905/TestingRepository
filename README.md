# TestingRepository

Sandbox repository for safely testing centralized GitHub Actions workflows, PR governance rules (`protect-master`), linting/security scans, and automated GitHub Pages deployments under `devendra0905`.

## Repository Structure

* `.github/` — Centralized configuration, Dependabot, and reusable GitHub Actions workflows connected to `CentralGitHubWorkflow` (`lint.yaml`, `security-scan.yaml`, `release-sync.yaml`, `central-gh-pages.yaml`).
* `Project1` — Sandbox test file
* `demo4.html` — Sample HTML file for Pages and lint testing
* `README.md` — Project overview and documentation
* `releasenotes.md` — Release notes and update history

## Branch Strategy

* `master` — protected production/main branch
* `release` — working branch for changes and Pull Requests
* `gh-pages` — auto-generated release notes site

For any query, please contact: [singh.devops2107@gmail.com](mailto:singh.devops2107@gmail.com)
