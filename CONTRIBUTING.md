# Contributing

Thanks for looking. acme-treasury is a cash forecast that is held to what happened:
every claim it makes is checked against a statement the bank issues later.
Everything below follows from that.

## What the project values

These are not style preferences; they decide what gets merged.

**A forecast is checked to the cent.** A change to what is forecast comes with a
test that moves the mocks' clocks and compares the forecast with the statement.

**Money is never a float.** Amounts are held in minor units.

**Say what is left out.** An item the forecast does not count is listed with the
reason, and what it cannot know is in the README, under
[What it cannot know](README.md#what-it-cannot-know).

**It reads, unless told to write.** Nothing is written to SAP without
`plan --apply`.

Unlike the mocks it takes dependencies, but few, and the README names each. A new
one needs a reason.

## Getting set up

It needs Julia 1.13, and Python 3.8 or newer for the mocks:

```bash
git clone https://github.com/rseufert/acme-treasury
cd acme-treasury
pip install mock-sap mock-bank mock-acme
julia --project=. -e 'using Pkg; Pkg.instantiate(); Pkg.test()'
bin/demo                                           # the mocks, a week of invoices, a forecast
```

## What a good pull request looks like

- **A branch and a pull request.** `main` takes neither a push nor a merge that
  has not passed `CI passed`.
- **One change.** Small, focused pull requests are easier to take than large
  ones. If you are unsure whether something fits, open an issue first.
- **A test that could fail**, against the mocks as they are published.
- **The fault in the right repository.** If a mock answers wrongly, the fix and its
  issue belong there.
- **The README kept true**, and a line in [`CHANGELOG.md`](CHANGELOG.md) under
  `## [Unreleased]` when it behaves differently. Nothing checks for one.
- **`Manifest.toml` changed on purpose.** It pins every package, so a pull request
  that moves a version says why.
- **A commit message that says what changed and why.** The why is the part a
  reader cannot reconstruct. Wrap at 72 characters.

**Merging.** The maintainer merges, after CI is green. **Squash is the only merge
method here**: one commit per pull request on `main`, so a change is reverted with
one revert and a bisect lands on a whole change. A squash writes a *new* commit,
so `git branch --merged` does not list a squashed branch; its pull request says
whether it was merged.

## Reporting a wrong forecast

Say which versions of the mocks, what the forecast said for the day, and what the
statement said.

Anything that could be a vulnerability goes to [`SECURITY.md`](SECURITY.md) first,
and not into a public issue.

## Releasing (maintainer)

A version is a tag on this repository and is published nowhere. Merge a pull request
that sets `version` in `Project.toml` and dates the section in `CHANGELOG.md`, then
tag that commit `v<version>`. A `v*` tag cannot be moved or deleted afterwards.

## Licence

By contributing you agree that your work is licensed under the
[MIT Licence](LICENSE), like the rest of the project.
