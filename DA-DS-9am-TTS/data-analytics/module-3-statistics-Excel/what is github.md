## What is GitHub?

GitHub is an online platform for storing and sharing projects. It uses Git, a version-control system that records changes to files, making it easier to track work, collaborate, and restore earlier versions. A project stored on GitHub is called a repository (or repo).

## Create a GitHub account

Visit github.com and choose Sign up.
Enter your email address, create a password, and choose a username.
Complete the verification steps and confirm your email address.
Sign in to your new account.

## Upload a project using the website

Select the + menu in the top-right corner and choose New repository.
Enter a repository name and choose whether it should be Public or Private.
Select Create repository.
In the new repository, choose Add file → Upload files.
Drag and drop your project files, or browse to select them.
Enter a short commit message, then choose Commit changes.

## Upload using Git from a terminal

For projects you will update regularly, install Git and run these commands from your project's folder. 
Replace the URL with the HTTPS URL shown in your GitHub repository.

git init
git add .
git commit -m "Add project files"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
For future updates, run:

git add .
git commit -m "Describe your changes"
git push
Security tip: Do not upload passwords, API keys, or private data. Exclude sensitive files using a .gitignore file before committing.