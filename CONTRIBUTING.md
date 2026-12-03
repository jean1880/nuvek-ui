# Contributing to @nuvek/ui

Thanks for taking the time to help. Bug reports, ideas, documentation fixes and code are all
welcome. This guide says how to get a change from an idea to a merged pull request.

Everyone taking part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

**Security problems are not reported in issues.** Follow [SECURITY.md](SECURITY.md) and use
GitHub's private vulnerability reporting.

## Reporting a bug

[Open a bug report](https://github.com/jean1880/nuvek-ui/issues/new?template=bug_report.yml).
Search the [open and closed issues](https://github.com/jean1880/nuvek-ui/issues?q=is%3Aissue)
first, and try `master`, where fixes land before a release. A small reproduction (the component,
its props and what you see) gets a bug fixed fastest.

## Before you write code

**Open an issue first for anything bigger than a small fix**: a new component, a new token, a
change of behaviour or a new dependency. A short discussion up front avoids a pull request that
cannot be merged as written. Typo fixes, small documentation fixes and obvious bug fixes can go
straight to a pull request.

The rules that most often decide a review:

- **Behaviour comes from Reka UI.** Focus, dismissal, ARIA and keyboard handling are not
  re-implemented here.
- **Tokens, not literals.** Colours, radius, shadows and motion come from `theme.css`.
- **A consumer's `class` always wins.** Variants go through `cn()`.
- **Accessible by default.** Every interactive component has an accessible name, keyboard access
  and a visible focus ring.
- **No HTML from props.** Nothing is rendered with `v-html`.
- **Nothing assumes one app.** A component never names a particular service or route.

## Setting up

You need Node.js 22 and npm.

```bash
git clone https://github.com/jean1880/nuvek-ui.git
cd nuvek-ui
npm ci
npm run playground   # the components in a local page
```

## Testing

What CI runs, and what to run before you push:

```bash
npm run typecheck
npm test
npm run build
```

- **A bug fix** comes with a test that fails without the fix.
- **A new component** comes with tests for its props, slots and keyboard behaviour.

## Commits

Commits follow [Conventional Commits](https://www.conventionalcommits.org/):

```text
fix(dialog): return focus to the trigger on close
feat(badge): add a warning variant
```

- **Types**: `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `style`.
- **Subject**: says what is now true, in lower case, without a full stop.
- **Body**: explains why, when the subject alone doesn't. Mention a breaking change as
  `BREAKING CHANGE:` in the footer.
- **Sign off every commit** (`git commit -s`). The `Signed-off-by:` line certifies the
  [Developer Certificate of Origin](https://developercertificate.org/): that you wrote the change
  or otherwise have the right to submit it under the project's licence. Pull requests with
  unsigned commits are not merged.

Write prose in Canadian English (colour, behaviour, centre, licence as a noun). Code identifiers
keep their own spelling.

## Pull requests

1. Run the checks above and make sure they pass.
2. Open the pull request against `master`. Its title follows the Conventional Commits format.
3. Link the issue with `Fixes #123`, so it closes on merge.
4. Add a screenshot for any visible change, in the light and dark schemes when colours change.
5. Update the README when a component, prop or token changes.

Releases are cut by the maintainer. Leave the version in `package.json` alone.

## AI-assisted contributions

Using AI tools in a contribution is fine. The responsibility for it stays with you: say so in the
pull request, understand every line, and run the checks yourself.

## Licence

@nuvek/ui is released under the [MIT Licence](LICENSE). By contributing, you agree that your
contribution is licensed under the same terms, and you certify the Developer Certificate of Origin
with your `Signed-off-by:` line.
