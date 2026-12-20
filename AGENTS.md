# Repository Guide

This repo is a Copier template for bootstrapping Python projects on Linux with AI-friendly defaults.

`python-project-template/` contains files rendered into a generated Python project. 

## Validation of the template

Generate a project locally:

```bash
uvx copier copy . test-project
```

Then run checks inside `test-project`:

```bash
make bootstrap
make check
```

## Validation of root

To run pre-commits and ruff you can use:
```bash
uvx prek run --all-files --config .pre-commit-config.yaml
uvx ruff check . --fix
uvx ruff format .
```
