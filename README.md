# 🚀 Git & GitHub Workflow Project

## 📌 Project Overview

This project demonstrates the fundamentals of **Git** and **GitHub** by creating and managing a simple web application using version control. It showcases a typical Git workflow used in software development and DevOps, including repository creation, branching, committing changes, creating Pull Requests, and merging code into the main branch.

---

## 🎯 Project Objectives

* Understand Git version control fundamentals.
* Learn how to work with local and remote repositories.
* Practice creating and managing branches.
* Perform commits and push changes to GitHub.
* Create and merge Pull Requests.
* Gain hands-on experience with a collaborative Git workflow.

---

## 🏗️ Workflow Architecture

```text
Local Project
      │
      ▼
Git Repository
      │
      ▼
GitHub Repository
      │
      ▼
Feature Branch
      │
      ▼
Commit Changes
      │
      ▼
Push to GitHub
      │
      ▼
Pull Request
      │
      ▼
Merge into Main Branch
```

---

## 🛠️ Technologies Used

* Git
* GitHub
* HTML5
* CSS3
* Visual Studio Code

---

## ⚙️ Implementation Steps

### 1️⃣ Create a GitHub Repository

* Created a new repository on GitHub.
* Cloned the repository to the local machine.

```bash
git clone <repository-url>
```

---

### 2️⃣ Create the Project Files

* Created the project structure.
* Added the main `index.html` file.

---

### 3️⃣ Initialize Git & Push Initial Commit

```bash
git add .
git commit -m "Initial commit"
git push origin main
```

---

### 4️⃣ Create a Feature Branch

Created a separate branch to develop new features without affecting the main branch.

```bash
git checkout -b feature-navbar
```

---

### 5️⃣ Commit Feature Changes

After making changes to the project:

```bash
git add .
git commit -m "Added navigation bar"
git push origin feature-navbar
```

---

### 6️⃣ Create a Pull Request

* Pushed the feature branch to GitHub.
* Opened a Pull Request.
* Compared the feature branch with the `main` branch.
* Reviewed the proposed changes before merging.

---

### 7️⃣ Merge the Pull Request

* Successfully merged the Pull Request into the `main` branch.
* Verified that all commits were merged.
* Deleted the feature branch after the merge.

---

### 8️⃣ Verify the Repository

* Confirmed the latest code was available in the `main` branch.
* Verified the commit history and merge status.

---

## 📂 Project Structure

```text
devops-git-project/
│
├── index.html
├── README.md
└── .git/
```

---

## 💡 Git Commands Used

```bash
git clone <repository-url>
git status
git add .
git commit -m "Commit message"
git push origin main
git checkout -b feature-navbar
git push origin feature-navbar
git pull origin main
git merge feature-navbar
```

---

## 🎯 Learning Outcomes

* Understood Git version control concepts.
* Worked with local and remote repositories.
* Created and managed feature branches.
* Performed staging, commits, and pushes.
* Created and merged Pull Requests using GitHub.
* Learned a real-world Git collaboration workflow used in DevOps projects.

---

## 🚀 Future Enhancements

* Add multiple feature branches.
* Practice resolving merge conflicts.
* Implement GitHub Issues and Projects.
* Configure GitHub Actions for CI/CD automation.
* Add branch protection rules and code reviews.

---

## 👩‍💻 Author

**Sakshi Suryawanshi**

GitHub: https://github.com/SAKSHISURYAWANSHI04
