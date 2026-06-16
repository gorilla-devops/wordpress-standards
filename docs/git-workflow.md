# Git Workflow

We use a **`main` / `dev` branch workflow** to keep collaboration clean and production safe.

## Branches

| Branch | Purpose |
|---|---|
| **`main`** | Production-ready. Only stable, tested code is merged here. No direct commits. |
| **`dev`** | Active development. Feature and fix branches merge here after review. |
| **`feature/<name>`** | New features. Branch off `dev`. Example: `feature/add-theme-options`. |
| **`fix/<name>`** | Bug fixes. Branch off `dev`. Example: `fix/header-alignment`. |
| **`hotfix/<name>`** | Urgent production fixes. Branch off `main`. Example: `hotfix/fix-404-error`. |
| **`release/<version>`** | Optional. Staging a release for final testing before `main`. |

> We use **one** model: `main` + `dev` + short-lived topic branches. There is no separate `develop` branch.

## Workflow for contributors

1. **Branch per task**, off `dev`:
   ```bash
   git checkout dev
   git pull origin dev
   git checkout -b feature/add-custom-footer
   ```

2. **Commit incrementally** with meaningful messages (see format below):
   ```bash
   git add .
   git commit -m "feat(footer): add support for custom footer text"
   ```

3. **Push and open a pull request** into `dev`:
   ```bash
   git push origin feature/add-custom-footer
   ```

4. **Code review** - at least one team member reviews. Address requested changes before merging.

5. **Merge into `dev`** and delete the branch:
   ```bash
   git checkout dev
   git merge feature/add-custom-footer
   git push origin dev
   git branch -d feature/add-custom-footer
   git push origin --delete feature/add-custom-footer
   ```

6. **Test on staging** - `dev` is deployed to staging/dev for testing.

7. **Release to production** - once tested and approved, merge `dev` into `main`:
   ```bash
   git checkout main
   git merge dev
   git push origin main
   ```

## Pull request guidelines

1. **Work in a branch** - never commit directly to `main` or `dev`.
2. **Write a clear description** - what changed and why.
3. **Assign a reviewer** - at least one team member.
4. **Ensure checks pass** - run linters/tests locally before requesting review.

## Commit message format

```
<type>(<scope>): <short description>
```

**Types:** `feat` (new feature), `fix` (bug fix), `docs` (documentation), `style` (formatting), `refactor` (restructuring, no behaviour change), `perf` (performance), `test` (tests), `chore` (maintenance).

**Examples:**
```bash
git commit -m "feat(theme-options): add support for custom header images"
git commit -m "fix(navbar): resolve mobile menu alignment issue"
git commit -m "docs(readme): add installation instructions"
```
