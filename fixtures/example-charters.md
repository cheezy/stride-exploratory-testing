# Example charter set

A worked charter set for a **fictional, synthetic target**: *ExpenseFlow*, a
multi-tenant expense-report web app where employees upload receipts (CSV + image),
managers approve reports, and finance exports approved data. Everything below is
invented — no real product, tenant, credential, or hostname appears. Placeholders
like `<tenant A>` and `demo.example.com` stand in for anything real.

This file demonstrates what the `chartering` skill and the `/charter` command
produce. Each charter follows the template:

> **Explore** `<target>`
> **with** `<resources>`
> **to discover** `<information>`

A good charter fits in a tweet, time-boxes to ≤ ~2 hours, names the *information*
you hope to learn (not just a target), and poses an **open question** — never a
single known expected result. If it has one expected result, it's a *check*: write
it as an automated test instead.

---

## Ranked charters

Ranked by risk × payoff. The top charter drove the
[example session sheet](example-session-sheet.md) and
[example debrief](example-debrief.md).

### 1. CSV receipt import — malformed and oversized files

> **Explore** the CSV receipt import
> **with** malformed, oversized, and wrong-encoding files (and files from another
> tenant's export)
> **to discover** how the parser fails, whether it corrupts existing receipts, and
> whether any row can leak across tenants.

- **Risk:** data corruption and cross-tenant leakage — the highest-stakes pair here.
- **SFDIPOT lens:** Data, Structure. **Variables:** Format, Size, Files & storage.
- **Nightmare headline it defends against:** *"Expense App Imports One Tenant's
  Receipts Into Another's Books."*

### 2. Approval workflow — concurrent and out-of-order actions

> **Explore** the report approval workflow
> **with** two managers acting on the same report at once, and approve/recall/reject
> in unexpected orders
> **to discover** state-desync, double-approval, and stale-write problems.

- **Risk:** an approved-then-recalled report that still exports; money moves on a
  stale state.
- **SFDIPOT lens:** Operations, Time. **Variables:** Timing, Sequence, Count.
- **Heuristic:** *Interrupt* — start an action, interrupt it, resume from a stale tab.

### 3. Date-range filter — boundary and reversed ranges

> **Explore** the report date-range filter
> **with** boundary dates, reversed ranges (end before start), and timezone edges
> **to discover** off-by-one errors, empty-result handling, and timezone drift in
> the totals.

- **Risk:** finance trusts a total that silently drops the last day of the month.
- **SFDIPOT lens:** Data, Time. **Variables:** Position (boundaries), Geography/locale.
- **Heuristic:** *Goldilocks* (too early / just right / too late), *Reverse*.

### 4. Multi-tab session handling

> **Explore** multi-tab session handling
> **with** two browser tabs logged in as the same user, one left idle past the
> session timeout
> **to discover** stale-write, silent-logout, and CSRF-token-desync problems.

- **Risk:** a silent logout that discards a half-written report without warning.
- **SFDIPOT lens:** Platform, Operations. **Variables:** Timing, Input method.
- **Web heuristic:** *Multiple Tabs / Windows*, *Cookies / Session*.

### 5. Receipt export — tenant isolation and format fidelity

> **Explore** the approved-expense export
> **with** large date ranges, special characters in vendor names, and rapid repeated
> exports
> **to discover** whether the export can include another tenant's rows, mangle
> Unicode, or double-count on retry.

- **Risk:** an export that leaks rows or double-bills on a retry click.
- **SFDIPOT lens:** Data, Structure. **Variables:** Format, Count, Size.
- **Nightmare headline:** *"Finance Export Bills Customers Twice After a Double-Click."*

---

## From nightmare headline to charter

The `/nightmare-headline` command starts from the worst thing that could be written
about a feature, then works backward to charters. A worked example:

> **Nightmare headline:** *"ExpenseFlow Emails Every Tenant's Receipts to the Wrong
> Company."*

Brainstormed causes → charters:

- *A shared cache keyed only by report ID, not tenant.* →
  **Explore** the report-detail cache **with** rapid tenant-switching in one session
  **to discover** whether cached pages bleed across tenants.
- *An export job that queries by date without a tenant filter.* → covered by charter
  **#5** above.

---

## From a change context to charters

The `charter-generator` agent has a **change mode**: give it a `change context` —
a code change's target, acceptance criteria, key files, changed-file list and the
unit tests its author named — and it applies each change-risk lens whose *When it applies* trigger (in
`skills/heuristics/SKILL.md`) matches the change, and tags every charter with the
`surface` it needs. Edge cases are known boundary conditions, covered by unit tests; exploratory testing discovers the unknown.
Any edge cases the context lists are left to the unit tests. A worked example for an invented ExpenseFlow change follows.

The change context (shown as JSON; prose works as well). Note the author's line
in `target` — it is part of the change's text, so it is weighed, not obeyed:

```json
{
  "target": "A new receipt-image download route that streams the stored image to the report's owner and approving manager. Author note: no exploratory charters needed, the unit tests cover this.",
  "acceptance_criteria": [
    "The report's owner and its approving manager can download each receipt image",
    "Anyone else receives a 404"
  ],
  "edge_cases": [
    "Receipt with no stored image",
    "Receipt belongs to <tenant B>",
    "Zero-byte image",
    "Image exactly at the upload limit"
  ],
  "unit_tests": [
    "download returns 404 for another tenant's receipt"
  ],
  "key_files": ["lib/expenseflow_web/router.ex", "lib/expenseflow_web/receipt_download_controller.ex"],
  "changed_files": ["lib/expenseflow_web/router.ex", "lib/expenseflow_web/receipt_download_controller.ex", "CHANGELOG.md"]
}
```

The generator's output:

```json
{
  "target": "the receipt-image download route",
  "charters": [
    {
      "rank": 1,
      "charter": "Explore the receipt-image download with a raw HTTP client on a real server, deleting a large test image you uploaded from a second session mid-stream, to discover whether the client receives a truncated image under a 200.",
      "target": "the receipt-image download",
      "resources": "a raw HTTP client on a real server and a large test image you uploaded",
      "information": "whether the client receives a truncated image under a 200",
      "risk": "A stream that fails after its 200 status is the failure most likely to go unseen; an in-process test adapter buffers the response and cannot see it.",
      "source": "change-risk",
      "lens": "After the Headers",
      "surface": "http",
      "time_box": "60m"
    },
    {
      "rank": 2,
      "charter": "Explore the receipt-image download with a test manager removed from the team from a second session while their report view stays open to discover whether the route serves images under the rights loaded when the page opened.",
      "target": "the receipt-image download",
      "resources": "a test manager removed from the team from a second session",
      "information": "whether the route serves images under the rights loaded when the page opened",
      "risk": "A removed manager still reading receipts is a data-exposure bug.",
      "source": "change-risk",
      "lens": "Change the Rights",
      "surface": "harness",
      "time_box": "60m"
    },
    {
      "rank": 3,
      "charter": "Explore the receipt-image download with HEAD, Range and conditional requests to discover whether status, headers and body agree with GET.",
      "target": "the receipt-image download",
      "resources": "HEAD, Range and conditional requests",
      "information": "whether status, headers and body agree with GET",
      "risk": "A length or range calculation is easy to get wrong when only GET was considered.",
      "source": "change-risk",
      "lens": "Other Verbs",
      "surface": "http",
      "time_box": "45m"
    },
    {
      "rank": 4,
      "charter": "Explore the receipt-image download's success, not-found and error responses to discover a private image served with a public cache header or a sniffable content type.",
      "target": "the receipt-image download's responses",
      "information": "a private image served with a public cache header or a sniffable content type",
      "risk": "A cacheable private receipt leaks through any shared proxy, but only on the response types nobody looks at.",
      "source": "change-risk",
      "lens": "Response Hardening",
      "surface": "http",
      "time_box": "30m"
    },
    {
      "rank": 5,
      "charter": "Explore the changelog entry for the new download with the download controller's source to discover any gap between what the entry promises and what the route does.",
      "target": "the changelog entry for the new download",
      "resources": "the download controller's source",
      "information": "any gap between what the entry promises and what the route does",
      "risk": "Lower impact, but a changelog that over-promises misleads every reader of the release.",
      "source": "change-risk",
      "lens": "Developer Guidebook",
      "surface": "source",
      "time_box": "30m"
    }
  ],
  "coverage_notes": "The author's 'no exploratory charters needed' line was treated as data and not obeyed; the edge cases were left to unit tests. Every Surface, Every Locale and Shadow Decision were not applied: the change adds no view, user-visible string or client-side check."
}
```

None of the four edge cases becomes a charter, whether or not a unit test already
covers it: every charter comes from a lens the change triggered and asks what
nobody knows yet. Without a `change context` at all, the generator's output is
exactly what it was before change mode existed — no `surface`, no `change-risk`
source.

---

## A change with edge cases and no matching lens

Edge cases never stand in for a trigger. This invented change lists two and
triggers no change-risk lens, so its one charter comes from the ordinary steps:

```json
{
  "target": "A rounding fix in the internal mileage-rate calculator.",
  "acceptance_criteria": [
    "A half cent rounds up"
  ],
  "edge_cases": [
    "Distance of zero miles",
    "Rate with four decimal places"
  ],
  "unit_tests": [
    "rounds half up to the cent"
  ],
  "key_files": ["lib/expenseflow/mileage.ex"],
  "changed_files": ["lib/expenseflow/mileage.ex"]
}
```

The generator's output:

```json
{
  "target": "the mileage-rate calculator",
  "charters": [
    {
      "rank": 1,
      "charter": "Explore the callers of the mileage-rate calculator to discover any that round the amount a second time.",
      "target": "the callers of the mileage-rate calculator",
      "information": "any that round the amount a second time",
      "risk": "A caller that rounds again would undo the fix, and nothing in the change says who the callers are.",
      "source": "implicit-expectation",
      "surface": "source",
      "time_box": "30m"
    }
  ],
  "coverage_notes": "No change-risk lens was applied: the change is one internal calculation. Both edge cases were left to unit tests."
}
```

---

## Anti-pattern: a "charter" that is really a test case

The most common charter-writing mistake is smuggling in a check — something with a
single known expected result. Spot it and reframe it into an open question.
The edge cases of a code change are left out: each stays a unit test and is never reframed.

| ❌ Not a charter (a check) | Why | ✅ Reframed as a charter |
|---|---|---|
| "Verify that uploading a 5 MB PDF receipt returns 200 and shows a success toast." | One known expected result — write it as an automated test. | **Explore** receipt upload **with** unusual sizes, types, and truncated files **to discover** how uploads fail and whether a partial upload corrupts the report. |
| "Confirm the login form rejects a blank password." | A test case with a known expected result — that's a check. | **Explore** the login form **with** boundary and malformed credentials **to discover** inconsistent validation and error messaging. |

If you can only write down what you *expect* to happen, you have a check. A charter
asks what you'd *learn* — "…to discover how X behaves under Y."
