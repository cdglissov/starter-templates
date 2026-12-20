## Summary

<!-- What changed and why? Link any related issues. -->

## Impact

<!-- How does this affect new projects or existing projects running `copier update`? Note any manual steps. -->

## Verification

<!-- Check the steps you completed. Include relevant Copier answers, results, or reasons for skipping checks. -->

- [ ] Generated a project with `uvx copier copy --vcs-ref=HEAD . /tmp/test-project`.
- [ ] Ran `make bootstrap`, staged generated files, and ran `make check` inside `/tmp/test-project`.
- [ ] Tested `copier update` on an existing project if applicable.
