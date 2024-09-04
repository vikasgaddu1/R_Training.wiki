Git and GitHub are two distinct tools that are often used together in software development, but they serve different purposes:
## Git:
This is a distributed version control system used to track changes in source code during software development. It allows developers to manage their code's history, collaborate with others, and experiment with new features through branching and merging. Git is installed locally on a developer's computer and can be used without an internet connection.
## GitHub: 
This is a web-based platform built on top of Git. It provides a cloud-based hosting service for Git repositories, enabling developers to store their code online and collaborate with others more easily. GitHub adds features such as user management, issue tracking, and integration with other tools, making it a powerful platform for collaborative software development.
In simple terms, Git is the tool that manages the code and its versions, while GitHub is a service that hosts this code online and facilitates collaboration among developers.
## Recommended YouTube Video

https://youtu.be/wpISo9TNjfU?si=ZbYzvgiaGZEG0XzG

https://youtu.be/Op_K-fBLxCg

## Most common GIT commands
# Most Commonly Used Git Commands

## Setup and Configuration
- `git config --global user.name "Your Name"`: Set the name for your commits.
- `git config --global user.email "your.email@example.com"`: Set the email for your commits.

## Starting a New Repository
- `git init`: Initialize a new Git repository.
- `git clone <repository-url>`: Clone an existing repository from a URL.

## Basic Snapshotting
- `git status`: Show the working tree status.
- `git add <file>`: Add file contents to the index (staging area).
- `git commit -m "commit message"`: Record changes to the repository.

## Branching and Merging
- `git branch`: List, create, or delete branches.
- `git checkout <branch>`: Switch to a branch.
- `git checkout -b <new-branch>`: Create and switch to a new branch.
- `git merge <branch>`: Merge a branch into the current branch.

## Sharing and Updating Projects
- `git remote add origin <url>`: Add a remote repository.
- `git push origin <branch>`: Push changes to a remote repository.
- `git pull origin <branch>`: Fetch and merge changes from a remote repository.

## Inspection and Comparison
- `git log`: Show commit logs.
- `git diff`: Show changes between commits, commit and working tree, etc.

## Advanced Commands
- `git reset <file>`: Unstage a file while retaining the changes in working directory.
- `git rm <file>`: Remove files from the working tree and from the index.

## Stashing
- `git stash`: Stash changes in a dirty working directory.
- `git stash apply`: Apply stashed changes.

## Tagging
- `git tag <tagname>`: Create a tag for the current commit.
- `git push origin <tagname>`: Push a tag to the remote repository.

# Usage Example
# To initialize a repository, add a file, and commit changes:
system("git init")
system("git add myfile.txt")
system("git commit -m 'Initial commit'")