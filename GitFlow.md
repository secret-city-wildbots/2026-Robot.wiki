# 🌿 GitFlow Overview

## What is GitFlow?
GitFlow is a Git branching model that involves multiple primary branches and feature branches to manage the life cycle of the code. Following a structure like this helps in several ways:

- ✅ Easy to understand who is working where  
- ✅ Supports parallel development  
- ✅ Safe release management (code is not merged into the **Master** branch unless it is fully tested and verified)  
- ✅ Good for versioned software code (if we need to revert changes or go back to an earlier version, this makes it easy to do)  

📖 Here is a good [read](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) on GitFlow by **Atlassian**.  
Now, GitFlow in its entirety may be overkill, but we can use many of its principles.  

---

## Main Branches
- **Master / Main** – The official release history of the Robot. This should always be **competition-ready code**.  
- **Develop** – Mirrors the master branch but serves as an **integration and testing branch** for features.  

---

## Feature Branches
- **Feature** – These branches add the bulk of the functionality to the code  
  - Example: `drivetrain`, `intake`, `pivot`, etc.  

---

## Hotfix Branches
- **Hotfix** – Used to quickly patch production releases  
  - Perfect for urgent fixes during competitions.  

See our [support document](https://github.com/secret-city-wildbots/2026-Robot/wiki#support-documents) for details on GitFlow.
