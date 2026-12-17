# Git Workflow

## Initialize
git init

## Create branches
git branch -M main
git checkout -b dev
git checkout -b feature

## Track changes
git add .
git commit -m "docs: add project README"

## Push branch
git push -u origin feature

## Merge through Pull Requests
Feature branches are merged into dev.
Tested dev changes are merged into main.
