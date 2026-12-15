# Changelog

Every tagged version of acme-treasury. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the versions
follow [semantic versioning](https://semver.org/spec/v2.0.0.html) - while the
major version is 0, a minor bump may change behaviour, and each entry says so
where it does. Nothing is published anywhere: a version is a tag on this
repository.

## [Unreleased]

### Added

- **The suite runs every Monday morning as well as on every push.** The
  mocks are installed as published, so a release of theirs can break the
  forecast with nothing pushed here; now a red run on `main` with no commit
  behind it says so within the week.
- **A table of the mocks each tagged version was tested against**, in the
  README under Tests, read from each release's own CI log.

### Fixed

- **The demo and the tests against the mocks failed with mock-sap 0.23.0.**
  It reads an invoice's date from `IDDAT` `012`, as SAP does, and refuses the
  `026` that `test/world.py` sent. Both now need mock-sap 0.23.0 or later: an
  older one ignores `012` and takes every invoice as due the day it is posted.
- **The morning after a payment came back, the forecast left its invoice out**
  ([#39](https://github.com/rseufert/acme-treasury/issues/39)), listed as
  refused by the bank, though that day's run pays it again. mock-bank gives
  such a payment the status `returned`, and the forecast took any status but
  `accepted` for a refusal. Only `rejected` is one now. And until SAP has read
  the statement with the return it has the invoice as paid, or as still in the
  first run: the forecast goes by the bank there, and pays it again on the
  first run after the day it came back, and only once, in whatever order the
  bank lists the two payments.
- **A credit memo was forecast as one more invoice**
  ([#41](https://github.com/rseufert/acme-treasury/issues/41)). A customer's
  credit of 500.00 beside an invoice of 900.00 came to 1,400.00 coming in,
  where 400.00 is right. SAP gives the amount without its sign, and the
  forecast now reads `DebitCreditCode` for it. A supplier's credit memo is
  still forecast as paid out, because mock-acme's payment run pays it as one
  more invoice
  ([mock-acme#95](https://github.com/rseufert/mock-acme/issues/95)).
- **With the bank ahead of UTC, a payment could be counted twice**
  ([#40](https://github.com/rseufert/acme-treasury/issues/40)). The day the
  bank received a file was read as the UTC day, the day before in Sydney, so
  the payment looked older than its invoice and the invoice was taken as
  still owed. It is the bank's own day now.
- **CI passed when the mocks could not be imported**
  ([#42](https://github.com/rseufert/acme-treasury/issues/42)): the tests that
  need them were skipped with a warning. Where `CI` is set that is now an
  error, so a broken release of a mock turns the weekly run red.

## [0.4.1] - 2026-10-13

### Fixed

- **After the cutoff, only today's run was moved to tomorrow** (#32). A
  forecast taken at 16:00 put an invoice due Wednesday on Wednesday, and
  Wednesday's run, at 16:00 like Monday's, settled it on Thursday: a day early
  on every payable no run had been seen for, and on the payment owed again
  after a return. The forecast now assumes the runs it has not seen keep
  today's hour, so after the cutoff every run's payment settles the business
  day after its day.
- Tested against mock-sap 0.21.0, mock-bank 0.9.0 and mock-acme 0.6.0.

## [0.4.0] - 2026-10-10

A payment is an invoice's by SAP's word as well as the bank's: the payment
run's claim on the open item, and the items a statement has settled.

### Added

- **A payment run's claim on an open item is read, and is SAP's word that the
  item is in payment** (#25). mock-sap 0.19.0 carries `PaymentRunID` and
  `PaymentRunDate` to the open item, and mock-acme 0.3.0's run writes them
  before its file goes. A claimed payable goes out on the run's day whether or
  not the bank's list has it, with `in payment run R1 of 2026-10-12` as its
  note, and no plan holds it. Where a payment at the bank fits two open items
  with the same number and amount, it is the claimed one's; the other is still
  owed. A mock-sap before 0.19.0 reads as before: no claim, and the bank's
  list decides.
- Tested against mock-sap 0.19.0, 0.20.0 and 0.21.0, mock-bank 0.9.0 and
  mock-acme 0.3.2 and 0.5.0. CI installs the mocks unpinned from PyPI. The README's figure for
  the seeded overdue receivables is 0.20.0's, 524,619.42 EUR, where it was
  0.19.0's 684,875.06.

### Fixed

- **A payment a statement has already settled in SAP was taken as another
  invoice's** (#29). Two suppliers number an invoice the same, for the same
  amount; the first is paid and its item settled by the next statement, and
  the second's open item was the only one left that fit the payment, so it
  was taken as paid, held by no plan, and paid by Wednesday's run under the
  floor. The forecast now reads the supplier items SAP settled in the last
  month beside the open ones, and decides the join once: each payment is one
  item's, a settled item first, then a claimed one, then one merely open.

## [0.3.0] - 2026-10-05

### Added

- **A plan for some customers late, not all of them at once** (#16).
  `--late-customers K`, with `--customers-late-up-to N`, keeps the floor
  whichever K customers are up to N business days late, each on their own.
  The output names the customers in the worst case, and says what the plan
  costs against trusting the due dates and against every customer late.
- Tests for `plan --apply` after the bank's cutoff.
- **A third film** (#17), `docs/films/treasury_late.gif`: a customer pays a
  day late, under the plan that trusted them and the plan that did not.
- `plan --json` has `cases`: each day's closing under the plan in every case
  it was held to.

### Fixed

- **A payment is an invoice's by more than its number.** The forecast joined
  an open item to a bank payment on the `EndToEndId` alone, so a second
  invoice with a number already paid was left out of the forecast as "at the
  bank". The payment must now also be for the item's amount and currency, and
  not older than the item.
- The tests' payment run keeps mock-acme's register in a file, so a run after
  the cutoff no longer pays an invoice twice. Two tests were marked broken for
  that, and it was this repository's helper, not mock-acme.

## [0.2.0] - 2026-10-05

### Added

- **A payment schedule** (#1). `planpayments(snapshot, scenario)` chooses which
  payables to hold, and until which business day, so that no day closes under
  the floor, at the least amount times business days held. It is a
  mixed-integer program in JuMP, solved by HiGHS. A floor no plan can keep is
  not an error: each day is held to the best closing any plan could give it,
  and `shortfall` names the worst.
- **`acme-treasury plan` and `plan --apply`** (#2). `plan` prints the schedule
  and writes nothing. `--apply` sets a payment block on each held invoice in
  SAP and lifts its own block, `--hold-code`, `T` by default, from each one it
  no longer holds. It never touches a block with another reason. This is the
  first write this repository makes to SAP.
- **The schedule is held to the bank's statements** (#3), as the forecast is:
  the demo week played against both mocks with and without it.
- **A plan that keeps the floor when customers pay late** (#11).
  `--customers-late-up-to N` holds one plan to the floor for every lateness
  from `--customers-late` to N, and says what the caution costs.
- **A second film** (#4), `docs/films/treasury_plan.gif`: the forecast under
  the floor, the plan, and eight statements on the planned line.
- **An index of the films** in `docs/films/index.json`, in the layout
  mock-films uses, with a `driven_by` for what else a capture ran.

### Changed

- **A receivable past its due date is still expected, inside the lateness
  assumed.** With `--customers-late 1`, an invoice due yesterday is expected
  today; before, anything due before today was overdue whatever was assumed.
  With no lateness assumed nothing changes.
- **An item under the schedule's own block is forecast, not left out:** it is
  an outflow on the day the schedule would let it go. Any other block is
  listed under "Left out" as before.
- The films moved from `docs/week.gif` to `docs/films/treasury_week.gif`.
- mock-acme is installed from PyPI.
- JuMP and HiGHS are dependencies.

## [0.1.0] - 2026-10-05

The cash forecast: a pure function of what mock-sap says is owed and what
mock-bank says it holds, checked against the `camt.053` statements the bank
then issues, with the first film. It was not tagged.

[0.3.0]: https://github.com/rseufert/acme-treasury/tree/v0.3.0
[0.2.0]: https://github.com/rseufert/acme-treasury/tree/v0.2.0
