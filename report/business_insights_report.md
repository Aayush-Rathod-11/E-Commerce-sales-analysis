# Business Insights Report
**E-Commerce Sales Analysis — Project 01, PlutoAcademy Data Analytics Internship**

**Analysis window:** January 2017 – August 2018 (complete months only; see Step 1 cleaning notes)
**Total revenue:** R$13,181,027 | **Total orders:** 96,211

---

## Insight 1 — No single category dominates; the top 5 are tightly clustered

**Finding (Chart 1 — Revenue by Category):** `health_beauty` is the #1 category at R$1,229,558 (9.3% of total revenue), but it's barely ahead of `watches_gifts` (R$1,163,466, 8.8%) and `bed_bath_table` (R$1,022,956, 7.8%). The top 5 categories span a narrow 6.7%–9.3% band — none is a runaway "hero" product line.

**Recommendation:** Don't over-concentrate marketing spend on `health_beauty` alone. Since revenue is spread across several similarly-performing categories, run cross-category bundle promotions (e.g. pairing `bed_bath_table` with `furniture_decor`) to lift basket size, and protect the business from a single-category demand shock by keeping ad spend diversified across the top 5.

---

## Insight 2 — November is a genuine, large seasonal spike — and it drops off hard

**Finding (Chart 2 — Monthly Revenue Trend):** Revenue jumped **52.4%** from October 2017 (R$648,248) to November 2017 (R$987,765, the single highest month in the dataset) — Brazil's Black Friday period — then fell **26.5%** the very next month to December (R$726,033).

**Recommendation:** Treat November as a planned, high-priority inventory and staffing event rather than reacting to it after the fact. Just as important: design a "post-Black-Friday" retention campaign (loyalty discounts, early access to January sales) aimed specifically at November's one-time buyers, to convert some of that spike into recurring December/January revenue instead of losing it all to the 26.5% drop-off.

---

## Insight 3 — Revenue is heavily concentrated in one state (São Paulo)

**Finding (Chart 3 — Regional Sales):** São Paulo (SP) alone generates R$5,055,587 — **38.4% of all revenue** — more than Rio de Janeiro (RJ, 13.3%) and Minas Gerais (MG, 11.7%) *combined*. The #2 and #3 states together still don't match SP alone.

**Recommendation:** This concentration is a business risk, not just a strength — a regional logistics disruption, a strong local competitor, or a downturn in SP would hit total revenue disproportionately hard. Recommend a deliberate regional-growth investment (localized marketing, faster shipping partnerships) targeted at RJ and MG, the two states with the clearest existing demand to build on.

---

## Insight 4 — The "average" order value is misleading — most customers spend far less than it suggests

**Finding (Chart 4 — Order Value Histogram):** Mean order value is R$159.79, but the **median is only R$105.28** — a large gap that means a small number of high-value orders (up to R$13,664) are pulling the average upward. The typical (median) customer is spending about 34% less than the average figure a manager might quote.

**Recommendation:** Stop using the mean alone to track "typical" customer spend — report median AOV alongside it. To actually raise what most customers spend, add checkout-stage upsell prompts ("frequently bought together") and a free-shipping threshold set just above the current median (e.g. R$120–150), nudging the bulk of orders — not just already-large ones — upward.

---

## Insight 5 — Reviews are polarized, not gradually declining — a red flag for a specific segment

**Finding (Chart 5 — Review Score Pie):** 59.2% of orders get 5 stars, which looks like a strong reputation overall. But the distribution is not a smooth decline from 5 to 1 stars — **1-star reviews (9.7%) are more common than both 2-star (3.1%) and 3-star (8.3%) individually.** That U-shape means a distinct subset of orders has a fundamentally broken experience (most likely severe delivery delays or damaged items), rather than satisfaction gradually eroding.

**Recommendation:** Don't manage this with a single "average review score" KPI — it hides the problem. Cross-reference the 1-star order segment against delivery timing data specifically; if late/damaged deliveries are the common thread (as is typical in this pattern), fixing logistics SLAs for that segment alone could meaningfully cut the 9.7% down without needing to touch the already-strong 5-star majority.

---

## Most Surprising Finding

Looking at the category × month heatmap (**Chart 6**), the assumption going in was that `watches_gifts`' success was mostly a Black Friday story, since it's the #2 category and Chart 2 shows a big November 2017 spike. But `watches_gifts`' single best month was actually **May 2018** (R$119,365) — outperforming its own November 2017 result (R$95,292) by 25%, well outside the Black Friday period. That suggests this category's growth is structural and ongoing, not a one-off seasonal effect — worth a deeper, separate look at what drove that May 2018 performance (a promotion, a new product line, or a supplier change) so it can potentially be repeated.

---
