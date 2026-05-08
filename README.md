# 🤖 assistant

GitHub Actions-powered platform for self-service repository management in your GitHub Enterprise Cloud organization.

All operations run as **manual workflow dispatches** — triggered via the GitHub Actions UI with full audit trails in the job summary.

---

## ✅ Prerequisites

### 1. Create a Personal Access Token (PAT)

You need a **Classic PAT** (or Fine-Grained PAT) with the following scopes:

| Scope | Why |
|---|---|
| `repo` | Create, delete, manage repo settings |
| `admin:org` | Add/remove teams from repos |
| `delete_repo` | Required to delete repositories |

Store it as an **organization secret** named `REPO_MANAGER_PAT`:
> `Settings → Secrets and variables → Actions → New organization secret`

Grant access to this (`assistant`) repository only, or to selected repos as needed.

### 2. Restrict Workflow Access (Recommended)

In this repo's settings, restrict which users can trigger `workflow_dispatch`:
> `Settings → Actions → General → Fork pull request workflows`

Use **environments** with required reviewers for the `delete-repo` workflow for an extra safety gate.

---

## 🔧 Workflows

### 🏗️ Create Repository — `create-repo.yml`

**Trigger:** `Actions → 🏗️ Create Repository → Run workflow`

| Input | Required | Description |
|---|---|---|
| `repo_name` | ✅ | Lowercase, hyphens only (`my-service`) |
| `repo_description` | — | Short description |
| `repo_visibility` | ✅ | `private` / `internal` / `public` |
| `team_slug` | — | Team to grant write access |
| `topics` | — | Comma-separated (`nodejs,api,microservice`) |
| `template_type` | ✅ | CI template: `generic`, `nodejs`, `python`, `java`, `docker`, `terraform` |

**What it does:**
1. Validates naming convention (lowercase, hyphens, 3–100 chars, no reserved names)
2. Creates the repo via GitHub API with `auto_init: true`
3. Applies branch protection to `main` (requires PR, dismisses stale reviews, blocks force push)
4. Sets topics on the repo
5. Scaffolds a `.github/workflows/ci.yml` from the selected template
6. Grants the specified team write access

---

### 🗑️ Delete Repository — `delete-repo.yml`

**Trigger:** `Actions → 🗑️ Delete Repository → Run workflow`

| Input | Required | Description |
|---|---|---|
| `repo_name` | ✅ | Exact repo name to delete |
| `confirm` | ✅ | Must type exactly `DELETE` |
| `reason` | ✅ | Reason (logged in audit summary) |

**Protected repos** (`assistant`, `platform-infra`, `.github`) cannot be deleted via this workflow.

---

### 👥 Manage Members — `manage-members.yml`

**Trigger:** `Actions → 👥 Manage Repository Members → Run workflow`

| Input | Required | Description |
|---|---|---|
| `repo_name` | ✅ | Target repo name |
| `action` | ✅ | `add-collaborator`, `remove-collaborator`, `add-team`, `remove-team` |
| `username_or_team` | ✅ | GitHub username or team slug |
| `permission` | — | `pull`, `push`, `maintain`, `admin` |

---

## 📁 Template Workflows

Stored in `templates/workflows/`. When a new repo is created, the selected template is pushed as `.github/workflows/ci.yml`.

| Template | Description |
|---|---|
| `generic` | Bare-bones placeholder |
| `nodejs` | Node.js matrix build (18.x, 20.x) with npm ci |
| `python` | Python matrix build (3.11, 3.12) with pytest + flake8 |
| `java` | Java 21 Maven build |
| `docker` | Docker Buildx + push to GHCR |
| `terraform` | fmt check + validate + plan on PRs |

---

## 🏷️ Naming Convention Rules

Enforced at creation time. Repos not matching these rules will be rejected:

- Lowercase letters, numbers, and hyphens only
- Must start with a letter
- 3–100 characters
- Cannot be a reserved name: `assistant`, `github`, `actions`, `admin`, `api`, `www`

---

## 📋 Audit Trail

Every workflow writes a structured summary to the **GitHub Actions job summary**, including who triggered it, what was done, and when. This is visible in `Actions → [run] → Summary`.

---

## 🔒 Security Notes

- The `REPO_MANAGER_PAT` secret should belong to a **dedicated service account** (not a personal account), so permissions are scoped and auditable.
- Consider adding a GitHub Environment with **required reviewers** on the `delete-repo` job for an approval gate before destructive operations.
- Rotate the PAT on a schedule (90 days recommended).
