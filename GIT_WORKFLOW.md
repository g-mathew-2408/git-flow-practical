# Git Workflow – Professional Branching and Merge Strategy

## 1. Initialize Repository

```bash
git init -b main
```

## 2. Initial Commit

```bash
git add README.md
git commit -m "Initial commit"
```

## 3. Create Development Branch

```bash
git switch -c develop
```

## 4. Create Feature Branch

```bash
git switch -c feature/login
```

## 5. Add Feature and Commit

```bash
git add .
git commit -m "Add login functionality"
```

## 6. Merge Feature into Develop

```bash
git switch develop
git merge --no-ff feature/login
```

## 7. Merge Develop into Main

```bash
git switch main
git merge --no-ff develop
```

## 8. Check Branches

```bash
git branch
```

## 9. Check Commit History

```bash
git log --oneline --graph --all
```

---

**Branching Strategy**

- `main` – Production-ready code.
- `develop` – Development integration.
- `feature/login` – New feature development.

**Merge Strategy:** Use `--no-ff` to preserve feature integration history.
