# 🚀 DevOps Daily Practice — December 2026

This repository contains daily hands-on DevOps practice covering Linux, Git, Docker, Kubernetes, Ansible, Terraform, AWS, and Shell Scripting.

## 📁 Project Structure

```text
Dec_2026_Manish_Pathnex/
├── README.md
├── coding-practice/
│   └── Day4.md
└── timings/
    └── Day4-10-Dec-2026.txt
```

## 🔀 Git Workflow

### 1. Update Main and Create Branch

```bash
git switch main
git pull origin main
git switch -c day-04-practice
```

### 2. Create Daily Files (PowerShell)

```powershell
New-Item -Path ".\coding-practice\Day4.md" -ItemType File
New-Item -Path ".\timings\Day4-10-Dec-2026.txt" -ItemType File
```

### 3. Commit and Push

```bash
git add .
git commit -m "Added Day 04 practice and timings"
git push -u origin day-04-practice
```

### 4. Create Pull Request

On GitHub, create a Pull Request from `day-04-practice` into `main`, review it, and merge.

### 5. Update Main and Delete Branch

```bash
git switch main
git pull origin main
git branch -d day-04-practice
git push origin --delete day-04-practice
```

## 🎯 Learning Goals

- Practice DevOps tools daily.
- Maintain organized coding and timing records.
- Learn Git branching, commits, Pull Requests, and merging.
- Build a practical DevOps portfolio.

**Repository:** [Dec_2026_Manish_Pathnex](https://github.com/Manish-022/Dec_2026_Manish_Pathnex)