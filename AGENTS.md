# Project context

`python-template/` is a Copier template for bootstrapping Python projects on Linux with AI-friendly defaults.

`src/repokit` is work-in-progress. It will automatically modify Github settings and setup rulesets.


## Validation of the template

Generate a project locally:

```bash
uvx copier copy --vcs-ref=HEAD . /tmp/test-project
```

Then run checks inside `/tmp/test-project`:

```bash
make bootstrap
git add .
make check
```

## Validation of root

To run pre-commits and ruff you can use:
```bash
uvx prek run --all-files --config .pre-commit-config.yaml
uvx ruff check . --fix
uvx ruff format .
```
