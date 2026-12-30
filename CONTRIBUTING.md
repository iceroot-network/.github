# Contributing to IceRoot

Thank you for helping. Simple or imperfect English is fine, and questions are welcome: open an issue
in the repository and ask.

These rules are for all IceRoot repositories. A repository may have its own `CONTRIBUTING.md` with the
exact commands. Please read both.

## One-minute checklist

- [ ] My pull request goes to `dev`, not to `prod`.
- [ ] It does one thing only, and [every changed line is needed](#change-only-what-you-need).
- [ ] New things are [in the right place](#put-new-things-in-the-right-place), not just at the end.
- [ ] It links an issue, or it [does not need one](#when-do-i-need-an-issue).
- [ ] The title looks like `fix(wallet): show the correct fee` ([types](#titles-and-commit-messages)).
- [ ] I ran the format and lint commands of the repository, where it has them. They pass.
- [ ] For code: I added tests, ran them, and wrote the commands and results in the pull request.
- [ ] I did not delete, skip or weaken a test to make it pass.
- [ ] I read and understand every line of my change. If an AI tool helped, I say which one.
- [ ] No secrets, and no security fault is described.

**Found a security fault? Stop.** Do not open an issue or a pull request. Report it privately as
[SECURITY.md](SECURITY.md) says.

## When do I need an issue?

**No issue needed** for:

- documentation, typos or tests only
- a small fix: it brings back the documented behaviour, in a few lines, with no change to a format,
  API or dependency

**Everything else needs an issue**, for example a new feature, a larger fix, or a change of a rule, a
file or network format, an API, a dependency or a tool. A repository can have an exception; its
`CONTRIBUTING.md` says so.

1. Open the issue and say what you want to do.
2. **Wait for a yes before you start to work.** A yes is a maintainer's comment in the issue, for
   example "Accepted, you can start". A label or a reaction is not a yes.
3. If nobody answers in 7 days, write one more comment in the issue. Silence is not a yes.

In the pull request, write `Closes #123` or `Refs #123`. Without an issue, explain the fault and add a
line that starts with `No issue:`, for example `No issue: small fix`. Titles that start with `docs` or
`test` do not need this line. A `feat`, a `style` or a breaking change (`!`) always needs an issue.

An accepted issue or an open pull request is not a promise to merge, and not a promise of a reward.

## Titles and commit messages

Use `type(scope): short summary` for the pull request title and for every commit. The scope is
optional. This is also true for merge commits: do not keep the default text. Write, for example,
`chore: merge dev into my branch`.

| Type | Use it for |
| --- | --- |
| `feat` | a new feature |
| `fix` | a fault that is repaired |
| `docs` | documentation only |
| `refactor` | new structure, same behaviour |
| `test` | tests only |
| `perf` | faster or smaller |
| `build` | build system or dependencies |
| `ci` | automatic checks |
| `style` | formatting only; only when a maintainer asked for it |
| `chore` | other upkeep |
| `revert` | undo an earlier change |

Put `!` before the colon for a breaking change: `feat(api)!: rename the fee field`.

## Format and lint

- Run the commands in the repository's `CONTRIBUTING.md` before you open the pull request.
- A change that is not formatted is sent back.
- Run the formatter. If it changes files that you did not work on, leave those changes out.

## Change only what you need

Every changed line must be needed for the purpose of your pull request. We send a pull request back,
without a review, when it:

- moves code to other lines, wraps lines again or reformats code that it does not need to change
- removes, shortens or rewrites existing comments, or deletes lines that are commented out
- renames or moves things on the way

A comment may change only if your change makes it wrong.

## Put new things in the right place

Do not just add new things at the end.

- **Sorted list?** Put the new entry at its sorted place. This is often true for imports, names,
  settings, word lists and translation files.
- **Not sorted?** Put it next to the things it belongs to. Do not sort the list on the way.
- **Functions, tests and headings:** put them beside related ones, in the order the file already has.
- **Names and titles:** use the style of the file, for example the same words and the same capitals.
- **Translation files:** add a new text key to every language file, at the same place. If you cannot
  translate it, use the English text and say so in the pull request.

## Tests

- **A fix** comes with a test that fails without the fix and passes with it.
- **New behaviour** comes with tests.
- **You run the tests** and write the commands and results in the pull request. Code that was not tested
  is not merged. A repository may name extra checks that CI or a maintainer can run for you.
- **If you cannot run a test**, open a draft pull request and say which test and why. We will help.
- Never delete, skip, weaken or edit a test only so that your change passes. If a test is wrong,
  say why.
- Documentation and comments need no test.

## New dependencies and tools

Open an issue first. Add them only after a maintainer says yes.

## AI tools

You may use them. Say which tool in the pull request and what it did. You are the author: you read and
understand every line, you ran the change, and you answer the questions about it.

## Branches

Fork the repository on GitHub and clone your fork. Make a work branch from the newest IceRoot `dev`
(put the repository name in the address):

```sh
git remote add upstream https://github.com/iceroot-network/REPOSITORY.git
git fetch upstream
git switch -c fix/my-change upstream/dev
# work and commit, then:
git push -u origin fix/my-change
```

Open the pull request from that branch against `dev`. `prod` is the released code; it only receives
pull requests from `dev`.

## Review

- Every outside pull request needs the approval of **two maintainers** on the newest commit.
- If you push a new commit, it is read again.
- If nobody answers in 7 days, write a comment on the pull request.
- Say why you make the change and how to try it. For changes to the screen, add screenshots at the
  affected sizes, and use the shared design tokens of the repository.

## Text and assets

Write documentation in plain, clear English. Say **validator** for a network validator. Keep licence
notices and compatibility names of third-party code. Everything in this repository is licensed as the
[README](README.md) says.

## Nodes

Nodes run on Linux servers. Windows, including WSL 2, is not supported for nodes.

## Contributor License Agreement

Before a pull request from outside the Mono Labs team can be merged, its author signs the [Contributor License Agreement](https://github.com/iceroot-network/.github/blob/prod/CLA.md) once. The CLA check on the pull request tells you how: you comment with one sentence, and your GitHub account name, the time and the pull request are recorded in the repository.

If you only report faults and have no pull request, post the same sentence on [this page](https://github.com/iceroot-network/programs/issues/51). It has the same effect.

You keep the copyright in your work. The agreement lets Mono Labs R&D LLC use your contribution under the licence the repository has today and, as IceRoot grows, under other terms, including commercial terms, and lets it change the licence of future releases. If you contribute for an employer, a client or a school, read section 8 of the agreement and write to legal@mono-labs.org before you open the pull request: a comment cannot sign for an organisation. A security patch that you send privately under the [security policy](SECURITY.md) is covered by the agreement too. A contribution earns no bounty until the agreement is signed.

The check stores your signature in `signatures/cla.json` on the `cla-signatures` branch of the repository where you sign. The public record includes your GitHub login and numeric ID, your comment and its link, the time, the pull request if there is one and the SHA-256 hash of the agreement. The check recognises the same signature across participating IceRoot repositories.

## Bounties

Some reports and merged contributions can earn ROOT. The terms, who can earn and how to claim are in
[BOUNTIES.md](BOUNTIES.md).

Maintainers: release and repository steps are in [MAINTENANCE.md](MAINTENANCE.md).
