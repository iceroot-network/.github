<!-- Title: type(scope): short summary. Base branch: dev. Rules: CONTRIBUTING.md -->

## What and why

## Issue
<!-- Write "Closes #123" or "Refs #123". If none is needed, write a line "No issue: reason"
     (titles with docs or test do not need it). -->

## Tests
<!-- The commands you ran and the result of each. For UI changes add screenshots. -->

## AI tools
<!-- "None", or the tool, what it did, and what you checked. -->

## Checklist

- [ ] One purpose, and every changed line is needed: no lines moved or wrapped again, no comments removed or rewritten.
- [ ] New functions, names, entries and texts are in the right place; sorted lists stay sorted.
- [ ] Format and lint pass, where the repository has them.
- [ ] For code: a fix has a test that fails without it, new behaviour has tests, and I ran them.
- [ ] No test weakened or skipped.
- [ ] No new dependency or tool without an agreed issue.
- [ ] I read and understand every line of my change, and I ran it.
- [ ] No secrets, and no security fault is described here.

## Production promotion

Maintainers only, for a pull request from `dev` to `prod`.

- [ ] The head is this repository's `dev`, the base is `prod`.
- [ ] Checks passed on the final commit (run link):
- [ ] Release owner:
- [ ] Documentation and design-system changes are included where needed.
