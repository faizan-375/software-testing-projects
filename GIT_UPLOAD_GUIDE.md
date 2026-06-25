# GitHub Upload Guide

This project contains large report files, so the recommended upload method is Git command line with Git LFS or GitHub Desktop.

## Option 1: Upload with Git Command Line and Git LFS

Open a terminal inside this folder:

```bash
cd software-testing-projects
```

Initialize Git:

```bash
git init
git branch -M main
```

Install and activate Git LFS:

```bash
git lfs install
```

The `.gitattributes` file is already included in this repository and is configured to track `.docx`, `.pdf`, `.pptx`, `.xlsx`, and image files with Git LFS.

Add and commit the project:

```bash
git add .
git commit -m "Initial upload of software testing reports"
```

Create a new empty repository on GitHub named:

```text
software-testing-projects
```

Then connect and push:

```bash
git remote add origin https://github.com/YOUR-USERNAME/software-testing-projects.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username.

## Option 2: Upload with GitHub Desktop

1. Open GitHub Desktop.
2. Choose **File > Add Local Repository**.
3. Select the `software-testing-projects` folder.
4. Publish the repository to GitHub.
5. Use the repository name `software-testing-projects`.

## Avoid Browser Upload

Do not upload this project through the GitHub website upload button because several report files are large. Browser upload commonly fails for large files.

## Suggested Commit Message

```text
Initial upload of organized software testing reports
```

## Useful GitHub Documentation

- GitHub large file documentation: https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github
- GitHub file upload documentation: https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository
- Git LFS documentation: https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-git-large-file-storage
