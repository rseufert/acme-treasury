# acme-treasury

[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**A cash forecast you can check.** It reads what
[mock-sap](https://github.com/rseufert/mock-sap) says is owed and what
[mock-bank](https://github.com/rseufert/mock-bank) says it holds, and says
what the account will close at on each of the next business days. Then the
clocks are moved, the payment run runs, and the bank's statements say whether
it was right.

```
mock-sap   ──open items──────────────▶
                                        acme-treasury  ──▶  closing balance, day by day
mock-bank  ──camt.052, payments,─────▶
             credits, clock, holidays

                        ... a week of mornings and nights ...

mock-bank  ──camt.053──▶  the same figure, or the test fails
```

![Monday's forecast is drawn as a line. Monday's statement lands off it, in red, by 9,300.00. Tuesday's forecast replaces the line and names the invoice the bank refused, and the next seven statements land on it](docs/films/treasury_week.gif)

*mock-sap 0.17.1 and mock-bank 0.7.0, played for a week by mock-acme 0.1.0's payment run: `film/capture.jl`. Every block is a `camt.053`.*

Most cash forecasts are never held to anything: by the time the day arrives
nobody looks back. Both mocks keep a clock a test can move, so here Monday's
forecast for the following Monday is compared, to the cent, with the statement
the bank issues for it.

Written in Julia. Unlike the mocks it takes dependencies:
[HTTP.jl](https://github.com/JuliaWeb/HTTP.jl),
[JSON.jl](https://github.com/JuliaIO/JSON.jl),
[EzXML.jl](https://github.com/JuliaIO/EzXML.jl),
[UnicodePlots.jl](https://github.com/JuliaPlots/UnicodePlots.jl), and
[JuMP](https://jump.dev) with [HiGHS](https://highs.dev) for the payment
schedule.

MIT licensed. By [Rick Seufert](https://rickseufert.com). Its
[page](https://rickseufert.com/acme-treasury/) has the films and the payment schedule.

---

## Quick start

It needs Julia 1.13 and, to have something to forecast, the two mocks and
[mock-acme](https://github.com/rseufert/mock-acme), whose payment run the demo's setup and the tests use:

```bash
pip install mock-sap mock-bank mock-acme
julia --project=. -e 'using Pkg; Pkg.instantiate()'
bin/demo
```

`bin/demo` starts both mocks on a Monday morning, posts a week's invoices and
a customer's payment, and forecasts it:

```
ACME  EUR  as of 2026-10-05 09:00, before the cutoff
Booked balance now       125,000.00

day                 opening              in             out         closing
Mon 05 Oct       125,000.00            0.00       -1,200.00      123,800.00
Tue 06 Oct       123,800.00        2,000.00            0.00      125,800.00
Wed 07 Oct       125,800.00            0.00      -80,800.00       45,000.00
Thu 08 Oct        45,000.00            0.00            0.00       45,000.00
Fri 09 Oct        45,000.00            0.00            0.00       45,000.00
Mon 12 Oct        45,000.00            0.00      -61,450.00      -16,450.00  <
Tue 13 Oct       -16,450.00       42,500.00            0.00       26,050.00
Wed 14 Oct        26,050.00            0.00            0.00       26,050.00

Lowest: -16,450.00 on Mon 12 Oct
Under the floor of 10,000.00 from Mon 12 Oct

What moves it
  Mon 05 Oct        -1,200.00  payable     INV-A             1000013
  Tue 06 Oct         2,000.00  credit                        Customer Ltd   PAYMENT
  Wed 07 Oct       -80,800.00  payable     INV-B             1000016
  Mon 12 Oct       -61,450.00  payable     INV-E             1000016
  Tue 13 Oct        42,500.00  receivable  0100000011        1000006

Left out
  blocked              -50.00  INV-C             1000013       payment block A
  overdue           29,496.20  0100000001        1000006       due 2025-10-11
  ...
```

An invoice due on Saturday the 10th is paid on Monday the 12th, a day before
the customer's money arrives, and the account is overdrawn for one night.

Against mocks that are already running:

```bash
bin/acme-treasury --sap http://127.0.0.1:8000 --bank http://127.0.0.1:8080
```

| Flag | Default | What it does |
| --- | --- | --- |
| `--sap` | `$SAP_URL`, or `http://127.0.0.1:8000` | mock-sap |
| `--bank` | `$BANK_URL`, or `http://127.0.0.1:8080` | mock-bank |
| `--account` | `ACME` | The account at the bank |
| `--days` | `10` | Business days to look ahead |
| `--customers-late` | `0` | Assume every customer pays this many business days late |
| `--customers-late-up-to` | off | The plan keeps the floor for every lateness from `--customers-late` to this. Give the forecast the same |
| `--late-customers` | off | With `--customers-late-up-to`: at most this many customers are late at once, each on their own, whichever they are. Give the forecast the same |
| `--release-blocked` | off | Assume every payment block is lifted |
| `--floor` | `0.00` | Flag a closing balance under this |
| `--plot` | off | Draw the closing balances in the terminal |
| `--json` | off | The forecast, or the plan, as JSON, amounts in minor units |
| `plan` | | As the first argument: the payment schedule instead of the forecast |
| `--apply` | off | With `plan`: set and lift payment blocks in SAP to match. **This writes to SAP**; without it nothing is written |
| `--hold-code` | `T` | The payment block that is the schedule's own |

The exit status is `0`, `1` when a closing balance is under the floor (with
`plan`: when no plan keeps it), and `2` when either side could not be read or
SAP refused a write, so it can stand in a pipeline.

## What it reads

| From | What | How |
| --- | --- | --- |
| mock-bank | The booked balance now | An intraday `camt.052`, asked for on the spot. Opening plus entries must be the interim balance, or it is not believed |
| mock-bank | Payments accepted and not yet settled, and settled payments due to come back | `GET /_mock/payments` |
| mock-bank | Money on its way in | `GET /_mock/credits` |
| mock-bank | Today, the cutoff, the holidays | `GET /_mock/state` |
| mock-sap | Open supplier and customer items, with due dates and blocks | `API_OPLACCTGDOCITEMCUBE_SRV` |
| mock-sap | The invoice number each payable's payment carries | `API_SUPPLIERINVOICE_PROCESS_SRV` |
| mock-sap | The payment run that has an item in flight, when one does | `PaymentRunID` on the same open item, from mock-sap 0.19.0 |
| mock-sap | The supplier items a statement settled in the last month, so the payment that settled one is nobody else's | The same cube, its cleared lines |

The `camt.052` and the two OData services are what a real bank and a real
S/4HANA system offer. The three `/_mock` reads are not: a real bank does not
tell you a payment will be returned on Thursday. That is the mock's control
plane, and what comes from it is labelled `payment`, `credit` or `return` in
the output, apart from what SAP said. That an invoice is in payment at all is
SAP's word, not the bank's: a payment run writes its identification on the
item before its file goes, as F110 does, and the bank's list then says when
the money settles, whether it was refused, and whether it comes back.

Asking for the `camt.052` leaves one message in the bank's mailbox each time.

It writes in one place, and only when told to: `plan --apply` sets and lifts
`PaymentBlockingReason` on `A_SupplierInvoice` with a `PATCH`, behind an
`X-CSRF-Token`. SAP carries the block to the open item.

## What it holds to

Each of these is a way a cash forecast is quietly wrong.

- **A payment at the bank is not owed twice.** SAP keeps an item open until a
  statement clears it, so on the morning after a payment run the same invoice
  is an open item in SAP and a debit at the bank. They are joined on the
  `EndToEndId` and counted once. The number alone is not enough, since two
  suppliers may use the same one: the payment is also for the item's amount,
  and did not reach the bank before the item was posted. When two items still
  fit, SAP's own word decides, and each payment is one item's: an item a
  statement has already settled takes the payment that settled it, then an
  item a payment run has claimed, and only then an item that is merely open.
- **An item a payment run has claimed is in payment.** SAP says so on the
  item itself, before the bank has the file. It goes out on the run's day
  whether or not the bank lists it, and no schedule may hold it: it is not a
  run's to select again.
- **A blocked item is not money going out.** It is listed with its block, and
  `--release-blocked` says what lifting them all would do.
- **An overdue receivable is not money coming in.** It was due once already.
  mock-sap 0.20.0 seeds six of them, 524,619.42 EUR in all, and a forecast
  that believed them would be comfortable and wrong.
- **A payment the bank refused will be refused again.** Its item stays open in
  SAP and every run selects it again; it is listed with the bank's reason.
- **A payment that will come back comes back, and is owed again:** the credit
  on the day of the return, and the payment once more on the next run. Once it
  is back, SAP still has the invoice as paid until it reads that day's
  statement, and the forecast goes by the bank. An invoice settled by hand on
  the very day its payment came back is counted as owed too: SAP gives the day
  of a clearing and not the hour, so nothing says which came first.
- **A credit the bank already holds replaces the receivable it names**, when
  the payer's reference or note carries the accounting document number. A
  payer who quotes nothing is counted beside the receivable, because nothing
  says they are the same money.
- **After the cutoff, today's run settles tomorrow, and so does every later
  one:** the forecast assumes the runs it has not seen keep today's hour.
  Nothing settles on a weekend or a holiday on the bank's list.
- **Another currency is not added up.** mock-bank does no FX and neither does
  this; an item in a currency the account is not in is listed.

It assumes a payment run every business morning, which pays each supplier item
on its due date. That is what `payment_run` in
[mock-acme](https://github.com/rseufert/mock-acme) does.

### The payment schedule

`--floor` says the account will go under. `planpayments` says what to do about
it: which invoices to hold, and until which business day, so that no day
closes under the floor. It is a small mixed-integer program, written in
[JuMP](https://jump.dev) and solved by [HiGHS](https://highs.dev), and like the
forecast it is a pure function of a snapshot.

![Monday's forecast is drawn and dips under a floor of 10,000.00 on Monday the 12th, in red. The plan holds INV-E until Tuesday the 13th and the line is redrawn without the dip. Eight statements then land on the planned line, none under the floor](docs/films/treasury_plan.gif)

*mock-sap 0.17.1, mock-bank 0.7.0 and mock-acme 0.1.0, with `plan --apply` before each morning's payment run: `film/capture_plan.jl`. Every block is a `camt.053`.*

On the demo week:

```console
$ bin/acme-treasury plan --days 8 --floor 10000
ACME  EUR  as of 2026-10-05 09:00, before the cutoff
A floor of 10,000.00 over 8 business days

Hold
  INV-E             1000016              61,450.00  due Sat 10 Oct, from Mon 12 Oct to Tue 13 Oct, 1 day

Lowest: 26,050.00 on Tue 13 Oct, where it was -16,450.00 on Mon 12 Oct

In SAP (nothing was changed: --apply does it)
  INV-E             1000016              61,450.00  to block until Tue 13 Oct
```

- **Nothing is held when nothing is wrong.** A forecast that keeps the floor
  gives an empty plan, and the solver is not called.
- **It only moves what a run would pay, and only later,** to a business day
  inside the horizon. Blocked and refused items, other currencies and payments
  already at the bank are not its to move.
- **The least lateness.** Of the plans that keep the floor, the one with the
  smallest sum of amount times business days held, so a large invoice is not
  held where a small one would do, and nothing is held longer than it must be.
- **A floor no plan can keep is not an error.** Holding everything to the last
  day gives every earlier day the best closing any plan can, so a day still
  under the floor then is held to that closing instead, and `shortfall(plan)`
  names the worst of them. The answer on that day is money, not timing.
- **The same snapshot gives the same plan.** Among plans of equal lateness the
  invoice due latest is held longest, then the next; invoices due the same day
  go by reference.
- **The solver chooses the days and nothing else.** The plan's forecast is
  made again by the forecast's own arithmetic, in whole minor units, and
  checked against the floor before it is returned.

- **Customers may be late.** The plan above trusts the customer's 42,500.00
  to arrive on Tuesday the 13th, the day it is due. If it comes on Wednesday,
  the block is lifted on Tuesday all the same and the account closes at
  -16,450.00: the overdraft the plan was for, a day later. With
  `--customers-late-up-to 1` the one plan keeps the floor whether customers pay
  on the day or a business day late. The holds are the same in every case,
  because a block is set before anyone knows which is true, and the output
  says what the caution costs:

  ```console
  $ bin/acme-treasury plan --days 9 --floor 10000 --customers-late-up-to 1
  Hold
    INV-E             1000016              61,450.00  due Sat 10 Oct, from Mon 12 Oct to Wed 14 Oct, 2 days

  Lowest: 26,050.00 on Wed 14 Oct, where it was -16,450.00 on Mon 12 Oct
  At worst: 26,050.00 on Wed 14 Oct, with customers 1 day late
  The caution costs 1 invoice-day more than trusting the due dates
  ```

  It is a plan, not a promise to wait: it is made again every morning, and on
  the morning the money is at the bank the invoice goes.

  ![One week played twice, with a customer who pays a day late. The plan that trusts the due date lifts its block on Tuesday the 13th and that day's statement lands in red at -16,450.00, under the floor. The plan that allows for a day late holds the invoice to Wednesday the 14th, and all nine statements land on its line](docs/films/treasury_late.gif)

  *mock-sap 0.18.0, mock-bank 0.7.0 and mock-acme 0.2.0, the customer's money paid in on the 14th: `film/capture_late.jl`. Every block is a `camt.053`.*
- **Or only some of them are late.** Every customer late in the same week is
  the cautious end, and with more than a few customers it holds invoices that
  had no need to wait. `--late-customers K` asks the question in between:
  each customer on time or late on their own, at most K of them at once, and
  the floor kept whichever they are. With two customers owing 30,000.00 and
  20,000.00 on the day two invoices fall due, allowing for both to be late
  holds both invoices; allowing for any one holds one, and the output names
  the customer the plan is for:

  ```console
  Any 1 customer anywhere from 0 to 1 business days late
  ...
  At worst: 10,000.00 on Tue 06 Oct, with 1000006 1 day late
  The caution costs 1 invoice-day more than trusting the due dates, and 1 fewer than every customer late
  ```

  With K of many customers there are too many cases to list, and the usual
  answer is to fold the worst case into the model. It is not needed here:
  holding an invoice changes nothing a customer pays, so each day's worst case
  is worked out before the solver runs, as what the K customers who would be
  missed most on that day would leave missing. The model is no bigger for it.
  A customer with a receivable already past due and still expected is late for
  certain, and is counted beside the K, not among them.
- **A receivable past its due date is still expected, inside the lateness
  assumed.** With customers a day late, an invoice due yesterday is expected
  today. A day after that it is overdue, as any receivable is when it has not
  come by the day it was expected, and no plan counts on it.

A plan is a list, and nothing pays later because a list says so: the payment
run pays every open item that is due and not blocked. `plan --apply` makes the
plan happen the way a user would, with a payment block on each held invoice,
lifted on the morning the plan pays it. The plan is stored nowhere but SAP.
Each business morning, in this order:

1. Post the bank's statements, so SAP knows what was paid yesterday.
2. `acme-treasury plan --apply --floor ...`: plan again from this morning's
   snapshot, block what should wait, release what should go.
3. The payment run.

- **`plan` without `--apply` never writes.**
- **It lifts only its own blocks.** Its holds carry one blocking reason,
  `--hold-code`, `T` unless told otherwise. An invoice somebody blocked with
  any other reason was blocked for a reason: it is never released, and never
  held either.
- **Applying twice changes nothing the second time.** The output says what was
  changed and what was already so.
- **A write SAP refuses is named, and the rest still happen.** The exit status
  is then 2, and the next morning's apply tries it again.
- **The forecast knows the schedule's block from anyone else's.** A blocked
  item is listed under "Left out"; an item the schedule is holding is an
  outflow on the day the schedule would let it go, planned again from the
  same snapshot. Give the forecast the `--floor` the plan is applied with.

mock-sap takes `T` as a blocking reason without being told of it. A real
system has a configured list, and the schedule's code would have to be on it.

## What it cannot know

A forecast taken on Monday morning expects to pay an invoice whose supplier
closed their account last week. The bank refuses it with `AC04`, the money
stays, and Monday's forecast was out by that invoice. Tuesday's lists it under
the bank's reason. `test/mocks.jl` holds both halves, because a forecast that
is checked has to say where it will be wrong.

The same goes for a customer who pays late, short or not at all, and for a
return the bank has not been told to make yet. `--customers-late` is an
assumption, not a prediction: both mocks are deterministic on purpose, so
there is no history here to fit a probability to.

## Tests

```bash
julia --project=. -e 'using Pkg; Pkg.test()'
```

`test/units.jl` holds each rule above against a snapshot written by hand; the
forecast is a pure function of one, so these need nothing running.

`test/mocks.jl` starts both mocks on a pinned clock and plays time forward.
The run each morning is mock-acme's `payment_run`, unchanged, so the forecast
is held to the reference integration and not to a chain written to agree with
it. A schedule is held to the same thing: not that the solver says the
floor holds, but that the bank's statements say it held.

| Test | What it proves |
| --- | --- |
| A week, forecast on Monday and every morning after | Eight forecasts, one each morning, and every closing balance in each of them is the closing balance of the `camt.053` for that day: a payable due on a Saturday, a blocked one, a credit that names nothing and a customer who pays on the due date and quotes the document |
| A return is forecast once the bank knows of it | Under `return-later`, Tuesday's forecast has the money back on Thursday and gone again on Friday, and the statements agree |
| What Monday cannot know | The closed account above: Monday is out by the invoice, Tuesday is not |
| A side that is down is named | SAP or the bank not answering is said in words, with exit status 2 |
| A plan applied in SAP | A dry run leaves SAP as it was; `--apply` blocks the held invoice and the second apply changes nothing; another reason's block is never touched; the block is lifted on its day and the run then pays it |
| Two suppliers, one invoice number | Globex's INV-7 is paid Monday and settled by Monday's statement; Umbrella's INV-7, for the same 60,000.00, is still owed: every morning's plan holds it to Thursday, each supplier is paid once, and every forecast is the statements' |
| A run's claim is read from SAP, and is SAP's word | After Monday's run the item it paid carries `R1` and the day; with the bank's list taken away, the forecast still has it going out on Monday, in payment run R1, and no plan holds it |
| A write SAP refuses is named | One `PATCH` answered 423 is reported with what SAP said, the other is still written, and the exit status is 2 |
| The demo week without the schedule | The statement for Monday the 12th closes at -16,450.00: the problem the schedule is for is real |
| The demo week with the schedule | Played with `plan --apply` before each run and a floor of 10,000.00, no statement closes under 26,050.00; INV-E is paid on Tuesday the 13th and every other invoice on its day; what is held only ever shrinks from one morning's plan to the next; and every morning's forecast, knowing its own holds, is the statements' |
| A floor the week's money cannot keep | With a floor of 50,000.00, Monday's plan names 26,050.00 on Wednesday the 14th as the one day under it, and that day's statement is that figure; every other day keeps the floor |
| The customer pays a day late, and the plan trusted the due date | The block is lifted on Tuesday the 13th, the money has not come, and that day's statement closes at -16,450.00 |
| The customer pays a day late, and the plan allowed for it | With `--customers-late-up-to 1`, no statement closes under 26,050.00, INV-E is paid on Wednesday the 14th, and every morning's forecast for customers a day late is the statements' |
| The customer pays on time, and the plan had allowed for a day late | Monday's plan holds INV-E to Wednesday; on Tuesday the money is at the bank and the invoice goes that day. The forecasts made before Tuesday were out for Tuesday by the invoice, and say so |
| One of two customers pays late, and the plan trusted the due dates | Two customers owe money on the day two invoices are due. One pays a day late, and that day's statement closes at -15,000.00 |
| One of two customers pays late, and the plan allowed for any one | With `--late-customers 1`, played once with each customer as the late one: no statement under the floor either time, and one invoice held a day |
| One of two customers pays late, and the plan allowed for both | No statement under the floor, and Monday's plan holds two invoices where allowing for one held one |
| After the cutoff, without the schedule | Every day played at 16:00, an hour after the cutoff: Monday's run settles on Tuesday, and Tuesday's statement closes at 5,000.00, as Monday's forecast said |
| After the cutoff, a run the forecast has not seen keeps today's hour | An invoice due Wednesday is paid by Wednesday's 16:00 run and settles Thursday, and a payment that comes back Thursday is sent again on Friday to settle Monday; every forecast from Tuesday is the statements', and Monday's, which could not know of the return, is not |
| After the cutoff, with the schedule | The plan is in days the money moves: INV-X is held from Tuesday to Thursday, the block is lifted on Wednesday evening, that run's payment settles on Thursday, and no statement is under the floor |
| What Monday's plan cannot know | The closed account, with a floor: Monday holds a small invoice to make room for a large one the bank then refuses, so the hold was for nothing. Tuesday's plan is made from what happened, and its forecast is the statement |

Played after the cutoff every day, each run starts before the statement that
would clear the day before's payment. What keeps it from paying again is
mock-acme's register, which `test/world.py` keeps in a file for each pair of
mocks.

They need a Python with both mocks and mock-acme installed, as in the quick
start: `MOCK_PYTHON`, or `python3`.
Without one they are skipped with a warning and the unit tests still run,
except where `CI` is set: there a missing mock fails the run.

CI installs the mocks as published on PyPI, unpinned, so a release of theirs
can break the forecast with nothing pushed here. The suite therefore runs on
a schedule as well, every Monday morning, and a red run on `main` with no
commit behind it is a mock that moved. What each tagged version was tested
against is what its own CI run installed, read from that run's log:

### Tested against

| acme-treasury | mock-sap | mock-bank | mock-acme |
| --- | --- | --- | --- |
| 0.4.1 | 0.21.0 | 0.9.0 | 0.6.0 |
| 0.4.0 | 0.21.0 | 0.9.0 | 0.5.0 |
| 0.3.0 | 0.18.0 | 0.7.0 | 0.2.0 |
| 0.2.0 | 0.18.0 | 0.7.0 | 0.2.0 |

It says tested against, not the lowest that works: nothing runs the tests
there. 0.1.0 was never tagged.

## The film

The film at the top is a real run. `film/capture.jl` starts both mocks, takes
the forecast every morning before the payment run and reads the statement
every night, and writes the two to `film/week.json`. `film/render.jl` draws
from that file alone, with [Makie](https://makie.org), in the look of the
films of the mocks themselves: a phosphor terminal, and red for a problem and
nothing else.

```bash
julia --project=. film/capture.jl                               # needs the mocks, as the tests do
julia --project=film -e 'using Pkg; Pkg.instantiate()'          # once: Makie is large
julia --project=film film/render.jl                             # docs/films/treasury_week.gif and .mp4
```

The film under [The payment schedule](#the-payment-schedule) is made the same
way, from a run of its own: the demo week with a floor of 10,000.00, and
`plan --apply` before each morning's payment run. The renderer calls no
solver; the plan it draws is the one the capture recorded.

```bash
julia --project=. film/capture_plan.jl                          # film/plan.json
julia --project=film film/render_plan.jl                        # docs/films/treasury_plan.gif and .mp4
```

A third is one week played twice, with a customer who pays a day late: first
with the plan that trusts the due date, then with `--customers-late-up-to 1`.
The line in each act is the case Monday's plan itself calls its worst, which
for a plan that trusts the due dates is the only case it has.

```bash
julia --project=. film/capture_late.jl                          # film/late.json
julia --project=film film/render_late.jl                        # docs/films/treasury_late.gif and .mp4
```

Makie is in its own environment under `film/`, so the forecast does not take
it as a dependency. The renderer needs the VT323 font:
`brew install --cask font-vt323`.

What the film shows is decided by the capture, not the renderer. One
supplier's account is closed at the bank and SAP does not know, so Monday's
forecast expects to pay 9,300.00 that the bank refuses. A statement that
closes where the forecast said is a green block on the line; one that does
not is red, with the distance drawn, and the next morning's forecast replaces
the line. In the second, the stretch of the forecast under the floor is red
until the plan replaces it. The held invoice is never red: holding it is the
fix.

### Publishing a film

The films are indexed the way [mock-films](https://github.com/rseufert/mock-films)
indexes its own, so that whatever reads its `docs/films/index.json`, as
rickseufert.com does, reads this one: one entry for each film, with its name
(stable for the life of the film), the GIF's hash and size, the date its bytes
last changed, the mocks and versions it was captured from, the capture's own
`source`, and its `alt` and `caption`. One field is this repository's own:
`driven_by` is whatever else the capture ran, and at which version, read from
the capture as `mock_versions` is. Here that is mock-acme, whose payment run
made the payments; `mocks` stays the mocks a film shows.

| File | What it is |
| --- | --- |
| `docs/films/words.json` | Written by hand and reviewed like code: each film's `alt`, `caption`, `mocks`, the capture and the renderer it is made from, and an optional `poster_ms` |
| `docs/films/index.json` | The manifest. Written by `film/record.jl`, so its numbers are never typed |
| `docs/films/<name>.sha256` | What the GIF was rendered from: its capture, its renderer and `film/look.jl`, in the format `shasum -a 256 -c` reads |

```bash
julia --project=. film/record.jl        # after rendering
```

The tests fail when a capture, a renderer or `look.jl` has changed since its
film was recorded, or when the manifest is not what recording now would
write, so this page cannot show a film the code no longer makes. A film marked
`finished` is public the next time a site reads the manifest; one that is
pulled is marked `withdrawn` by hand and never dropped. The `alt` and
`caption` claim nothing the capture does not show, and say what the capture
script did itself.

## Layout

| File | What is in it |
| --- | --- |
| `src/forecast.jl` | The forecast: a pure function of a snapshot and a scenario |
| `src/schedule.jl` | The payment schedule: what to hold so the forecast keeps the floor |
| `src/apply.jl` | What SAP has to be told for a plan to happen, and telling it |
| `src/snapshot.jl` | What a snapshot is: open items, payments, credits, the balance, the day |
| `src/wire.jl` | Reading both mocks over HTTP |
| `src/calendar.jl`, `src/money.jl` | Business days, and amounts as whole minor units |
| `src/report.jl`, `src/cli.jl` | The table, the plot, the JSON and the command line |
| `test/world.py`, `test/harness.jl` | The suppliers, the customers and the morning's payment run; starting both mocks |
| `film/` | The captures, and the films drawn from them; `look.jl` is what the two share, and `films.jl` and `record.jl` keep the manifest |
| `docs/films/` | The films, what each was rendered from, and the manifest of them |

## Out of scope

| Left out | Why |
| --- | --- |
| Probabilities | Nothing in two deterministic mocks to fit them to. Scenarios are stated assumptions |
| FX and more than one account | One account, one currency, as mock-bank's accounts are |
| Direct debits and NACHA | The payment run this follows pays by `pain.001` credit transfer |
| Early-payment discounts, late-payment penalties, supplier priority | The schedule costs lateness by amount and days alone; it reads no terms that price a late day and no mark on a supplier who should not be kept waiting |
| Clearing customer items in SAP | Nothing in the chain does it yet, so a paid receivable stays open there and is recognised by the credit that names it |

## Contributing

[CONTRIBUTING.md](CONTRIBUTING.md) says how to set up, what a pull request needs and
how changes are merged, and [SECURITY.md](SECURITY.md) how to report a vulnerability
privately.

## See also

[mock-sap](https://github.com/rseufert/mock-sap),
[mock-edi](https://github.com/rseufert/mock-edi) and
[mock-bank](https://github.com/rseufert/mock-bank),
[mock-acme](https://github.com/rseufert/mock-acme), the integration between
them, and [rickseufert.com](https://rickseufert.com/examples/) for the worked examples
that use them together. The week behind the join rule above, two suppliers
with one invoice number, is two films of
[mock-films](https://github.com/rseufert/mock-films):
[with the run's claim](https://github.com/rseufert/mock-films/blob/main/docs/films/twins_film.gif)
and [without it](https://github.com/rseufert/mock-films/blob/main/docs/films/twins_unclaimed_film.gif).
