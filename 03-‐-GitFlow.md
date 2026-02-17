# 🌿 GitFlow Overview

## What is GitFlow?
GitFlow is a Git branching model that involves multiple primary branches and feature branches to manage the life cycle of the code. Following a structure like this helps in several ways:

- ✅ Easy to understand who is working where  
- ✅ Supports parallel development  
- ✅ Safe release management (code is not merged into the **Master** branch unless it is fully tested and verified)  
- ✅ Good for versioned software code (if we need to revert changes or go back to an earlier version, this makes it easy to do)  

📖 Here is a good [read](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) on GitFlow by **Atlassian**.  
Now, GitFlow in its entirety may be overkill, but we can use many of its principles. See our [support document](https://github.com/secret-city-wildbots/2026-Robot/wiki#support-documents) for details on GitFlow.  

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

## How We Do Branching/Merging For Code Changes

1. Checkout the primary development branch and ensure it is up-to-date
   * `git checkout dev`
   * `git pull`
2. Create a new branch for your code changes, prefix it with `feat/`
   * `git checkout -b feat/new-thing`
   * Never push changes to another person's branch without coordinating with them first
3. Write new code, commit it, push it
   * `git add ./file_that_i_changed.py`
   * `git commit -m 'Why I changed a thing'`
   * `git push -u origin feat/new-thing`
      * You only need the `-u origin feat/new-thing` on the first push up to GitHub and then you can just use `git push`
4. While developing, occasionally rebase on the primary dev branch to pick up others' changes on dev that were merged in after you branched off of it
   * `git checkout dev`
   * `git pull`
   * `git checkout feat/new-thing`
   * `git rebase dev`
   * `git push --force-with-lease`
5. When finished developing, squash your commits into 1-2 organized commits if necessary
   * Say you have (10) messy commits beyond `develop` and you want (2) organized ones
     * `git rebase -i HEAD~10`
     * Use your text editor to manage how commits get squashed together
     * `git push --force-with-lease`
   * https://thoughtbot.com/blog/git-interactive-rebase-squash-amend-rewriting-history
6. Log into GitHub and create a Pull Request for your branch
