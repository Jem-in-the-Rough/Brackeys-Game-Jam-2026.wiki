# Git / Branch Workflow

> [!IMPORTANT]  
> **Always pull before push**. Never work directly on `main`.

## Branch Strategy

* **main**: Final, stable build only. Never commit here directly.
* _named_: Integration branch for personal work.

## Standard Workflow

> [!TIP]  
> **GitHub Desktop** or **VSCode Git Graph** to visualize branches.

1. **Start work**
   ```bash
   git checkout main
   git pull origin main
   git checkout -b feature/your-feature-name
   ```
2. **Work & commit often**
   ```bash
   git add .
   git commit -m "feat: player jump + double jump"
   git push origin feature/your-feature-name
   ```
3. **When feature ready**
   ```bash
   git checkout develop
   git pull origin develop
   git merge feature/your-feature-name
   git push origin develop
   ```
**4. Create Pull Request** → Team review → Merge → `main`

## Unity .gitignore (CRITIQUE)

> [!WARNING]  
> Verify that this `.gitignore` is active at the root:

```text
[Ll]ibrary/
[Tt]emp/
[Oo]bj/
[Ll]ogs/
UserSettings/
*.csproj
*.unityproj
Build/
Builds/
```

**✅ Files to commit:**

```text
Assets/ (scripts, scenes, prefabs)
ProjectSettings/
Packages/manifest.json
```

**❌ Files NOT to commit:**

```text
Library/ (se régénère toujours)
Build/
UserSettings/
```

## Quick Commands

| Action           | Command                          |
|------------------|----------------------------------|
| Update local     | `git pull origin main`           |
| New feature      | `git checkout -b feature/name`   |
| Check status     | `git status`                     |
| See changes      | `git diff`                       |
| Commit all       | `git add . && git commit -m "msg"` |
| Push branch      | `git push origin branch-name`    |