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

## Pending — fill in immediately after each step

These are not done. Each line names the check that closes it.

- [ ] **Stripe link audited** (Felix — not possible from a session, see above).
      Check: link `9B614o2OH89w4pl33YcAo00` in the Stripe dashboard carries
      **one recurring $49 price and no one-time line item**, is in **live** mode,
      and is active. If so, #29's only remaining defect is stale text.
- [ ] **#29's stale text fixed.** Check: the `FOUNDING_SEAT_CHECKOUT_URL` doc
      comment no longer says "+ $199 one-time setup" — #31 abolished that fee for
      the founding tier, and it is now verified gone from the live page.
- [ ] **#29 merged and deployed.** Check: grep the live bundle for
      `buy.stripe.com/9B614o2OH89w4pl33YcAo00` and record the bundle filename.
      Today that string is **0**, which is the correct pre-merge baseline.
- [ ] **Button clicked on the live site** (Felix). Check: it opens the $49
      recurring checkout with no setup fee shown. This is the verification that
      counts — a deployed bundle containing the URL proves the link shipped, not
      that the checkout is right.
