# Git Practical Assignment
## 📘 Task Overview
This assignment covers the following Git and GitHub operations:

1. Creating and initializing a repository
2. Cloning repository locally
3. Working with branches
4. Committing changes
5. Resolving merge conflicts
6. Creating and merging pull requests

---
## 🛠️ Steps Performed

### 1. Created a GitHub Repository
- Repository name: `git-practice-task`
- Initialized with `README.md`

### 2. Cloned Repository Locally
```bash
git clone https://github.com/<username>/git-practice-task.git
cd git-practice-task
```
### 3. Modified README on Main Branch
- Added name and course info to ```README.md```

- Staged and committed the changes
```bash
git add README.md
git commit -m "Added name and course info"
git push origin main
```
### 4. Created and Switched to Branch ```feature-A```

- Created ```index.html``` with sample HTML code
![HTML Code for Feature A](/html%20code.png)
```
git checkout -b feature-A
git add index.html
git commit -m "Added index.html in feature-A"
git push origin feature-A
```
### 5. Created Pull Request for ```feature-A```
```
PR created from feature-A → main
```
### 6. Created New Branch feature-B
- Modified same ```index.html``` to create a conflict

![HTML Code for Feature A](/htmlcode1.png)

```
git checkout -b feature-B main
git add index.html
git commit -m "Conflicting change in feature-B"
git push origin feature-B
```
- PR created from feature-B → main

### 7. Merged ```feature-A``` PR
- ```feature-A``` was successfully merged into ```main```

### 8. Merged feature-B PR (Conflict Occurred)
- Merge conflict occurred in index.html

### 9. Conflict Resolution
- Pulled latest ```main``` into ```feature-B```

- Resolved conflict in ```index.html```

![HTML Code for Feature A](/htmlcode2.png)

```
git add index.html
git commit -m "Resolved merge conflict in index.html"
git push origin feature-B
```
### 10. Completed the Merge
- Final PR from ```feature-B``` merged after conflict resolution.
![HTML Code for Feature A](/Screenshot%202025-08-03%20221156.png)

### ✅ Summary
This assignment provided a solid hands-on experience with Git operations like:

- Creating and managing repositories

- Working with branches

- Creating pull requests

- Managing and resolving merge conflicts

It helped simulate a real-world collaborative environment, improving both technical and workflow-related Git skills.