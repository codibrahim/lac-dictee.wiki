# Git Workflow

<img width="800" height="937" alt="GitWorkflowAnimation" src="https://raw.githubusercontent.com/codibrahim/lac-dictee/main/docs/maps/GitWorkflowAnimation.gif" />

## Branch Strategy

```
main          ← stable, always working
feature/xxx   ← one branch per feature/issue
```

## Daily Workflow

```bash
# Start a new feature (link to issue number)
git checkout -b feature/ocr-upload

# Work, commit often
git add .
git commit -m "feat(ocr): add image upload UI #3"

# Push and open PR
git push -u origin feature/ocr-upload
gh pr create --title "feat: OCR image upload" --body "Closes #3"

# Merge directly (no review needed — solo project)
gh pr merge --squash
```

## Commit Message Format

```
feat(scope): description #issue-number
fix(scope): description
docs(scope): description
chore(scope): description
```

## PR Rules

- Every feature = 1 branch + 1 PR
- Always link the issue: `Closes #X`
- Merge with squash to keep history clean
- No review required (solo project)

## Labels

| Label | Meaning |
|-------|---------|
| `setup` | Project setup |
| `enhancement` | New feature |
| `bug` | Bug fix |
| `sprint-1` | Sprint 1 scope |
| `sprint-2` | Sprint 2 scope |
| `sprint-3` | Sprint 3 scope |
