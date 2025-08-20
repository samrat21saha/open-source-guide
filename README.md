# 📝 Open Source Contribution Cheat Sheet

A step-by-step quick reference for contributing to any GitHub project.

---

## 1. Fork & Clone
```bash
# Fork the repo on GitHub (UI)

# Clone your fork
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

---

## 2. Add Upstream Remote
```bash
# Add original repo as upstream (one-time)
git remote add upstream https://github.com/<original-owner>/<repo-name>.git
```

---

## 3. Sync with Upstream
```bash
git fetch upstream
git checkout main
git merge upstream/main   # or git rebase upstream/main
```

---

## 4. Create a New Branch
```bash
git checkout -b <type/short-description>
```
**Branch naming convention:**
- `fix/...` → bug fix
- `feat/...` → new feature
- `docs/...` → documentation
- `chore/...` → cleanup/refactor

---

## 5. Make Changes → Commit
```bash
# Stage changes
git add .

# Commit changes
git commit -m "type(scope): short message (Closes #<issue-number>)"
```
**Examples:**
- `fix(auth): resolve login crash (Closes #12)`
- `docs(readme): improve setup instructions`

---

## 6. Push Branch
```bash
git push -u origin <branch-name>
```

---

## 7. Open a Pull Request (PR)
- **Base repo:** original → `main` (or `dev`)
- **Head repo:** your fork → your branch
- **PR Title:** clear + concise
- **PR Body:**
  - Related issue (`Closes #X`)
  - Summary of changes
  - Screenshots (if needed)

---

## 8. Respond to Reviews
- Make fixes → commit → push → PR auto-updates

---

## 9. Keep Your Fork Updated
```bash
git checkout main
git fetch upstream
git merge upstream/main

# Push to your fork
git push origin main
```

---

## 🔑 Workflow Recap
**Fork → Clone → Branch → Change → Commit → Push → PR → Sync**
