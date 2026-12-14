# Security

## What this is, which decides what counts

`acme-treasury` is a cash forecast that reads two **mocks**, mock-sap and
mock-bank, on data somebody made up. It is run from a checkout and published
nowhere. It is a client and serves nothing: it listens on no port. It writes in
one place and only when told to: `plan --apply` sets and lifts payment blocks in
SAP.

This file says plainly what is a vulnerability in such a thing and what is not.

## In scope

Something that could harm the machine it runs on, when it is run as intended,
against the mocks:

- an answer from a mock that gets it to run code, or to read or write a file it
  was not asked to
- sending anything to a host other than the two it was given
- writing to SAP without `--apply`
- a workflow here that could be got to run with more than read access

## Not in scope

These are known; a report about one of them will be closed with a pointer here:

- no authentication and no TLS towards the mocks, which ask for neither
- a mock, or anybody who can answer in its place, telling it something untrue:
  it believes the systems it talks to
- a forecast or a plan that is wrong. That is a bug, and a valuable one, but it is
  an issue rather than a vulnerability: open it in the tracker
- a vulnerability in one of the Julia packages it uses, which is best reported to
  that package. If it needs a newer version pinned here, an issue will do

## Reporting

Use GitHub's private vulnerability reporting: the **Security** tab of this
repository, then **Report a vulnerability**. That keeps the report private until
there is something to say about it, and it does not require you to find an email
address.

Please do not open a public issue for anything in the "in scope" list.

Expect a first reply within a week. This is a small project maintained in
spare time; there is no on-call rotation and no paid support.

## Which versions get fixed

The current `main`, and nothing else. A version here is a tag and not a published
package, so the fix is on `main` first and in the next tag.
