# Build log — crmpinoygeneral

Append-only record of what was changed, what was verified, and **how** it was
verified. One entry per merge or deploy. A claim with no check beside it is not
an entry.

Rule this file exists to serve, from CLAUDE.md: *verify after write.* Five bugs
this year were "reported success, nothing happened". An entry here is the
evidence, not the intention.

---

## 2026-11-13 — Review of #29, #30, #31 (no merges)

**Changed:** nothing in the product. Added `PR_Review_Verdicts.md` on
`review/pr-verdicts-nov12` (PR #35).

**Verdicts:** #31 MERGE · #30 MERGE · #29 FIX FIRST. Order #31 → #30 → #29.

| Claim | How it was checked | Result |
|---|---|---|
| #31 leaves Solo/Agency/Multi-Office fees intact | read the resulting tree, not the diff's silence | `$199`/`$499`/`$999` at lines 134/151/169 **byte-identical to `main`**; still rendered by the untouched `+ {p.setup}` |
| #31 amends the PRODUCT.md paragraph | read both versions | amended — setup fees survive as a concept, founding exemption added |
| #31 updates the pricing footnote | diffed `main` vs branch | updated: "Founding agencies pay no setup fee. On other tiers the setup fee is billed once at onboarding, not monthly." |
| #29's CTA target | quoted the literal from the diff | `https://buy.stripe.com/9B614o2OH89w4pl33YcAo00` — real, **live mode** (no `test_` path prefix), replaces `#book-demo` |
| #29 hardcodes a seat count | grepped the branch tree | **no**. `first 20 only` is byte-identical to `main` — pre-existing, and a cap not a tally |
| #29 vs #31 conflict | **real merge commits** in throwaway worktrees, both orders | **clean both ways, no rebase.** All three touch `app/page.tsx`; none touch the same lines. #30 is footer-only |
| #30 required coverage | read the rendered sections | all five present: Supabase US region, retention, CCPA, 5-row subprocessor table, contact address |
| #30's `us-west-2` claim | queried the live project | **true** — `fetiakfllzxwibqzfedh` reports `region: us-west-2` |
| #30 labelled boilerplate | read title + body | yes, in the title **and** the first line |
| Secrets in any diff | grepped all 605 added/removed lines for `sk_live`/`sk_test`/`pk_live`/`whsec_`/`service_role`/JWT/`AKIA`/`ghp_`/PEM/assignments | **none.** Only external URL is the Stripe payment link, which is public by design |
| CI | Vercel commit statuses | #29, #30, #31 all **green on both** Vercel projects |

**Blocking defect found (#29):** its Stripe link was built on pricing #31
abolishes. #29's description and its code comment both say "+ $199 one-time
setup"; #31 removes that fee. Verified by merging both and reading the result —
the page says *"No setup fee — founding agencies onboard free"* above a button
opening a checkout created to charge $199.

**Method correction worth keeping:** the first pass grepped #30 for the words
"retention", "CCPA" and "subprocessor" and found **zero** — which would have
read as missing sections. All three exist under different headings ("How long we
keep it", "California privacy rights"). Grepping for the word instead of the
concept produces a false negative.

---

---

## 2026-12-09 — #31 and #30 merged and deployed · #29 still open

**Changed:** `main` now carries #31 and #30. #29 untouched. Nothing else pushed.

Every row below was measured against the live site after the deploy, not
predicted from the diff.

| Claim | How it was checked | Result |
|---|---|---|
| #31 actually merged | `gh api` on the PR, not a listing | `merged: true`, merge commit **`2b03e25`** |
| #30 actually merged | same | `merged: true`, merge commit **`598e78f`**; `main` head = **`598e78f`** |
| It reached production | Vercel deployment list | `dpl_9cQdML4N…` at `598e78f`, state **READY** |
| **Paid-tier setup fees survived #31** | occurrence counts in the live home page (160,706 chars) | `$199`, `$499`, `$999 one-time setup fee` → **2 each**. This was the review's main worry about #31 and it holds: the fee is gone only from the founding tier |
| Old founding setup-fee line gone | same | `the Solo-tier rate` → **0** |
| Founding exemption live | same | `No setup fee` → **2** |
| Footnote live | read the rendered text | *"Founding agencies pay no setup fee. On other tiers the setup fee is billed once at onboarding, not monthly. Data migration available as a one-time service…"* |
| #30's footer links live | same page | `/terms` **2**, `/privacy` **2**, `Terms of Service` **2**, `Privacy Policy` **2**, `info@pinoygeneralinsurance.com` **4** |
| `/terms` returns 200 | fetched it | **200**, `x-matched-path: /terms`, `x-vercel-cache: PRERENDER`. Fees section names Stripe, governing law is California |
| `/privacy` returns 200 | fetched it | **200**, `x-matched-path: /privacy`, prerendered |
| #30's five required sections render | read the rendered page, not grepped for keywords | all five: Supabase **`us-west-2`, Oregon**; "How long we keep it"; 5-row subprocessor table (Supabase, Vercel, Stripe, Sentry, Dreamlit); "California privacy rights" (CCPA/CPRA); contact |
| **#29 correctly NOT live** | same page | `buy.stripe.com` → **0**, `#book-demo` → **11**. The CTA still scrolls to the demo form, which is what an unmerged #29 should look like |

The last row is a negative control, and it is the one that makes the rest
trustworthy: the same measurement that found #31 and #30 shipped also found #29
absent. A method that reported everything present would have proved nothing.

**Counts of 2 are not duplicates.** Next.js serves each string once in the
server-rendered HTML and once in the RSC payload in the same document, so `2` is
the expected figure for one visible occurrence.

**The Stripe dashboard audit could not be done from this session.** Reported
rather than worked around:

- There is **no Stripe tool** in this session. Searched the tool surface; the
  only billing-shaped connectors are Beehiiv and Fourthwall.
- The dashboard is an authenticated web app behind Felix's login, and
  `buy.stripe.com` is **not on this environment's network allowlist** — a fetch
  failed at DNS (`getaddrinfo ENOTFOUND`).
- I did not request an allowlist change (a hosted checkout is client-rendered,
  so a fetch would likely return a JavaScript shell, not the price) and did not
  request a Stripe API key (a live payments credential stored on the environment
  is disproportionate for checking one $49 price).

So that item stays open below, with Felix as the only person who can close it.
Per the original instruction it also **gates #29**: if the link carries one
recurring $49 price and no one-time line item, #29's only remaining defect is
stale text.

---

---

## 2026-12-09 (later) — Stripe link audited by Felix: **clean**

**Changed:** nothing. This closes the item that gated #29.

Felix opened the link in the Stripe dashboard and sent the page. Read off it:

| Claim | How it was checked | Result |
|---|---|---|
| It is the same link | URL on the payment-link page | `https://buy.stripe.com/9B614o2OH89w4pl33YcAo00` — exact match for the literal in #29 |
| **One line item, no setup fee** | the Products table on that page | **one row only** — "Agila Founding Agency", `$49.00 USD / month`, quantity 1, adjustable quantity No. **No `$199` line item exists** |
| $49 and recurring | page header and product row | `$49.00 USD / month` in both |
| Active | Details block | `Status: Active`, created Sep 25 |
| Live mode | no test-mode banner on the page; URL carries no `test_` prefix | **live** |
| Right Stripe account | the link is present in the signed-in account | confirmed. The account's $0.00 gross volume is consistent with an offer nobody has bought yet, not with a wrong account |

**So the review's blocking defect on #29 is now narrowed, not cleared.** The
*checkout* is correct — it charges $49/month and nothing else, which is exactly
what #31's "no setup fee" copy promises. What remains is that #29's own text
still describes the old pricing:

- the `FOUNDING_SEAT_CHECKOUT_URL` doc comment says "+ $199 one-time setup"
- #29's PR description says the same

That text is now wrong in two directions at once: #31 abolished the founding
setup fee in the UI (verified live above), and the Stripe link never charged it.
Nobody would be overcharged — but the next person reading that comment would
believe a fee exists that neither the page nor the checkout has.

---

---

## 2026-12-09 (later still) — #29's stale text fixed, in code and in the PR body

**Changed:** one comment in `app/page.tsx` on #29's branch, and #29's PR
description. No behaviour. Pushed to `feat/founding-seat-stripe-link`
(`61e7038..0272804`) with Felix's approval; **not merged** — merges are his.

| Claim | How it was checked | Result |
|---|---|---|
| Doc comment no longer asserts the fee | read the file after editing | now reads "$49/mo locked for life, no setup fee", and records the dashboard verification plus "read the link in Stripe" for the next reader |
| Diff is comment-only | `git diff` | 9 insertions / 2 deletions, every changed line inside the block comment |
| PR body no longer asserts the fee | re-fetched the body from the API after the PATCH | stale phrase **0**, correction **1**, dated note **1**, paid-tier fees still stated **1**, footers intact |
| It still merges into current `main` | `git merge-tree --write-tree` against `origin/main` @ `598e78f` | **clean**, exit 0 |
| The merged page is coherent | inspected the merged `app/page.tsx` blob | founding block reads *"No setup fee — founding agencies onboard free"*; `the Solo-tier rate` **0**; Stripe URL **1**; "Claim a founding seat" **1** |
| CI on the new head | Vercel commit statuses on `0272804` | **green on both projects** (`pinoygeneralcrm`, `crmpinoygeneral`) |

**A count that nearly became a false finding, again.** The merged-result grep
returned `+ $199 one-time setup fee` → **1**, which read as "#31's removal did not
survive the merge". It is line 154 — the **Solo tier's** own setup fee in the
`PLANS` array, which #31 deliberately kept. The founding block's line is gone and
replaced. Third time this week a bare count pointed the wrong way; the fix each
time was to print the surrounding lines before believing it.

**What was NOT verified locally, stated plainly.** `node_modules` is absent in
this container, so `npm run check` was not run — a lint "passing" without
dependencies installed is one of the five "reported success, nothing happened"
bugs this file exists to prevent. The change was verified structurally
(comment delimiters balanced, no injected `*/`, the `const` line untouched) and
then by **both Vercel builds**, which run `next build` and therefore typecheck.

---

---

## 2026-12-09 — #29 merged and deployed; the founding CTA now takes money

**Changed:** Felix merged #29 as **`82ed738`**. `main` head = `82ed738`, both
Vercel projects green. All three reviewed PRs (#31, #30, #29) are now live.

| Claim | How it was checked | Result |
|---|---|---|
| #29 is on `main` | `git merge-base --is-ancestor` against `origin/main` | yes — `82ed738`, "Merge pull request #29" |
| CI on the merge commit | Vercel commit statuses | **green on both** (`pinoygeneralcrm`, `crmpinoygeneral`) |
| **The link shipped** | occurrence count in the live agilams.com HTML | `buy.stripe.com/9B614o2OH89w4pl33YcAo00` → **2** (one visible: server HTML + RSC payload) |
| **It is the button's `href`, not loose text** | printed 200 chars of context around **both** occurrences | `<a href="https://buy.stripe.com/9B614o2OH89w4pl33YcAo00" class="flex-shrink-0"><button …>` — wired, in both the HTML and the RSC payload |
| The CTA still reads right | same | "Claim a founding seat" → **2** |
| #31 survived #29 landing on top | same | `No setup fee` **2**; `the Solo-tier rate` **0**; Solo `$199` / Agency `$499` / Multi-Office `$999` one-time setup fee **2 each** — paid tiers untouched |
| #30 survived too | same | `/terms` **2**, `/privacy` **2** |

**The number that confirms the whole thing: `#book-demo` went 11 → 9.** Before
the merge it was 11; now 9. One visible CTA counts twice (HTML + RSC), so a
delta of exactly 2 means **precisely one** anchor changed from the demo scroll to
the Stripe checkout — no more, no less. A bare "the URL is present" would not
have ruled out the button still pointing at `#book-demo` with the URL sitting
somewhere else on the page. The before/after delta does.

**The copy and the checkout finally agree.** The page says *"No setup fee —
founding agencies onboard free"* immediately above a button that opens a
checkout carrying one `$49.00 USD / month` line item and no one-time charge.
That was the review's original blocking objection to #29, and it is now closed
from both ends: the dashboard audit proved the link, this proves the button.

---

## Pending — fill in immediately after each step

One item left, and it is the only one a session cannot do.

- [ ] **Button clicked on the live site** (Felix). Check: clicking "Claim a
      founding seat" on agilams.com opens the $49/month Stripe checkout with no
      setup fee shown. Everything above proves the button is wired to the right
      URL and that the URL is configured correctly — **a click is still the only
      thing that proves the two work together end to end.**
