# DMIT SLA Explained: What the 99% Uptime Guarantee Actually Covers, How Compensation Works, and Whether the Policy Holds Up in Practice

Most hosting providers bury their SLA language in a wall of legal text and hope you never read it. DMIT doesn't exactly put it on a billboard, but once you find it, the terms are surprisingly specific — and that specificity matters a lot if you're considering them for anything that can't go down.

Here's everything about the DMIT SLA that's actually worth knowing.

---

## What "99% SLA" Means in Real Numbers

A **Service Level Agreement (SLA)** is a contractual commitment from a hosting provider that their service will remain available for a certain percentage of time. If they miss that target, you're owed compensation.

DMIT's current guarantee sits at **99% uptime**. That sounds like a lot, but run the math: 99% over a month means roughly 7.2 hours of acceptable downtime. Not seconds. Hours. For a production application where you're losing revenue every minute a page doesn't load, that number is worth thinking about before signing up.

The important thing is that DMIT actually writes their compensation tiers into their Terms of Service rather than leaving it vague. The structure is:

- **SLA falls below 99%** → half a month's hosting credit
- **SLA falls below 95%** → full month's credit
- **SLA falls below 90%** → two months' credit

That's real accountability. Most budget providers write something like "we'll use reasonable efforts to restore service," which means nothing. DMIT commits to specific thresholds with specific payouts.

👉 [Check DMIT's current plans and pricing](https://www.dmit.io/aff.php?aff=13832)

---

## The 3-Day Window You Can't Miss

Here's the part that catches people off guard.

To actually claim an SLA credit, you have to follow DMIT's procedure within **three days of the triggering event**. If you wait a week, notice the downtime on your invoice, and then try to file — you've waived your right to compensation. Gone.

This is standard across most hosting contracts, but it's worth flagging because the natural instinct when a server goes down is to focus on getting things back up, not on opening a ticket for a credit claim. Both need to happen within that window.

Practically: when you experience downtime, open a support ticket documenting it. Even if you're not sure whether it hits the SLA threshold. The ticket creates a paper trail. If the outage qualifies, you have your evidence. If it doesn't, you've lost nothing.

---

## What the SLA Covers (and What It Doesn't)

The DMIT SLA covers service availability for their hosted VMs. Standard exclusions apply — force majeure events (political disruption, natural disasters, war), problems that originate outside DMIT's network, and issues caused by the customer's own configuration.

One thing that's specific to DMIT's network setup: **IP accessibility guarantees vary by product tier**.

- **Premium and Eyeball network profiles** guarantee the first connection is reachable in all countries
- **Tier 1 products** don't carry that guarantee — their IPs aren't guaranteed to be accessible from China, Russia, or other countries with national filtering

This matters if you're buying a server with the expectation that it'll be reachable from mainland China. Tier 1 plans are cheaper, but that accessibility uncertainty is the trade-off. If guaranteed reachability is non-negotiable, you need Premium or Eyeball.

---

## How DMIT Handles Traffic Overages (Quietly Relevant to Uptime)

There's a softer version of "downtime" that most providers handle badly: what happens when you hit your monthly traffic cap.

A lot of budget hosts just cut your service. Hard stop. Your site is down until the billing cycle resets.

DMIT throttles instead. When you exceed your allocation, they drop speeds to somewhere in the 50–100 Mbps range depending on location and tier, but the server stays up. A slow page is better than a dead page, especially if your downtime clause gets triggered by a hard cutoff. This policy doesn't make it into most DMIT reviews, but it's meaningfully better than the alternative.

---

## The Network Tiers and Why They Matter for SLA Performance

DMIT's SLA is the same across their product lines, but the actual reliability experience isn't identical — and understanding the tier structure helps you pick the right product for your uptime requirements.

They run four locations: **Los Angeles (LAX), Hong Kong (HKG), Tokyo (TYO), and San Jose (SJC)**. Within each location, they offer three network profiles:

| Profile | Routing | Best For |
|---|---|---|
| **Premium (Pro)** | CN2 GIA + premium backbones | Mission-critical, China-optimized workloads |
| **Eyeball (EB)** | CMIN2/CMI routes | Performance/budget balance, China connectivity |
| **Tier 1 (T1)** | Standard international routing | Non-China international hosting |

The practical SLA difference: during DDoS events or congestion, Premium routing is more resilient because DMIT's routing agreements with CN2 GIA carriers include protection provisions. Tier 1 plans may see route changes during network attacks — that's in DMIT's own documentation.

Late 2025, DMIT's Hong Kong and Tokyo nodes faced a sustained DDoS campaign. What stood out wasn't the attacks themselves — that happens to every serious hosting provider eventually — but the response: affected customers received free compensation servers, discounts on new services, and transparent communication throughout. The SLA credit system is one piece of accountability; how a provider behaves during an incident is another.

---

## Full Plan Comparison: Pricing, Specs, and Which SLA Tier Fits

All plans run on AMD EPYC processors with NVMe SSD storage, KVM virtualization, and include 1 IPv4 + 1 IPv6 /64.

### Los Angeles (LAX) — Premium Network

| Plan | vCPU | RAM | Storage | Traffic | Price | |
|---|---|---|---|---|---|---|
| LAX.Pro.WEE | 1 core | 2 GB | 20 GB SSD | 1 TB/mo | $36.9/yr | [ Get this plan](https://www.dmit.io/store/lax-premium?aff=13832) |
| LAX.Pro.TINY | 1 core | 2 GB | 20 GB SSD | 1 TB/mo | $88.88/yr | [ Get this plan](https://www.dmit.io/store/lax-premium?aff=13832) |

*CN2 GIA routing: all three major Chinese carriers optimized. Top-tier latency stability even during peak hours.*

### Los Angeles (LAX) — Eyeball Network

| Plan | vCPU | RAM | Storage | Traffic | Price | |
|---|---|---|---|---|---|---|
| LAX.EB.WEE | 1 core | 1 GB | 10 GB SSD | 1 TB/mo | $39.9/yr | [ Get this plan](https://www.dmit.io/store/lax-eyeball?aff=13832) |
| LAX.EB.TINY | 1 core | 2 GB | 20 GB SSD | 2 TB/mo | $79.9/yr | [ Get this plan](https://www.dmit.io/store/lax-eyeball?aff=13832) |

*CMIN2 routing. Apply code **LAX-EB-LAUNCH-NON-MONTHLY-RECURRING-20OFF** for 20% off recurring on quarterly or annual billing.*

### Los Angeles (LAX) — Tier 1 Network

| Plan | vCPU | RAM | Storage | Traffic | Price | |
|---|---|---|---|---|---|---|
| LAX.T1.WEE | 1 core | 1 GB | 10 GB SSD | 1 TB/mo | $36.9/yr | [ Get this plan](https://www.dmit.io/store/lax-tier1?aff=13832) |
| LAX.T1.TINY | 1 core | 2 GB | 20 GB SSD | 2 TB/mo | $6.9/mo | [ Get this plan](https://www.dmit.io/store/lax-tier1?aff=13832) |

*International routing only. No China optimization. Cheapest entry point into DMIT's infrastructure.*

### Hong Kong (HKG) — Premium Network

| Plan | vCPU | RAM | Storage | Traffic | Price | |
|---|---|---|---|---|---|---|
| HKG.Pro.TINY | 1 core | 2 GB | 20 GB SSD | 400 GB/mo | from $298/yr | [ Get this plan](https://www.dmit.io/store/hkg-premium?aff=13832) |

*CN2 GIA + AS9929 + CMI. Geographic proximity to mainland — real-world latency under 150ms even at peak traffic.*

### Hong Kong (HKG) — Eyeball Network

| Plan | vCPU | RAM | Storage | Traffic | Price | |
|---|---|---|---|---|---|---|
| HKG.EB.TINY | 1 core | 2 GB | 20 GB SSD | 400 GB/mo | From ~$6.9/mo | [ Get this plan](https://www.dmit.io/store/hkg-eyeball?aff=13832) |

*CMI bidirectional + CT163 return. Middle ground between price and China performance.*

### Hong Kong (HKG) — Tier 1 Network

| Plan | vCPU | RAM | Storage | Traffic | Price | |
|---|---|---|---|---|---|---|
| HKG.T1 (Annual) | 1 core+ | 2 GB+ | 20 GB+ SSD | 1 TB+/mo | From $36.9/yr | [ Get this plan](https://www.dmit.io/store/hkg-tier1?aff=13832) |

*Apply code **HKG-T1-ANNUALLY-45OFF-RECUR** for 45% lifetime discount on annual plans, plus spec upgrades: more vCPU, double disk, 50% more memory.*

### Tokyo (TYO) — All Tiers

| Plan | Profile | Starting Price | |
|---|---|---|---|
| TYO.Pro | Premium / CN2 GIA | From $6.9/mo | [ Get this plan](https://www.dmit.io/store/tyo-premium?aff=13832) |
| TYO.EB | Eyeball / CMI | From $6.9/mo | [ Get this plan](https://www.dmit.io/store/tyo-eyeball?aff=13832) |
| TYO.T1 | Tier 1 international | From $6.9/mo | [ Get this plan](https://www.dmit.io/store/tyo-tier1?aff=13832) |

*Tokyo Tier 1 code: **2025-TYO-T1-HI-GSL-NON-MONTHLY-30OFF** — 30% off for life on quarterly or annual billing.*

### San Jose (SJC) — Tier 1

| Plan | Notes | Price | |
|---|---|---|---|
| SJC.T1 | 20 Gbps DDoS protection built-in, China routing (CT163/CU169/CMI) | From monthly | [ Get this plan](https://www.dmit.io/store/sjc-tier1?aff=13832) |
| SJC.T1 Unmetered | Unlimited bandwidth, throttled above rate | Annual plans | [ Get this plan](https://www.dmit.io/store/sjc-unmetered?aff=13832) |

*Annual unmetered plans: code **SJC-Unmetered-Annually-30OFF** for 30% off.*

---

## Who the SLA Actually Protects (and Who It Doesn't)

Let me be direct here: the DMIT SLA is solid for what it is, but it's not an enterprise SLA. The compensation tiers are real and the thresholds are specific. But if you're running an e-commerce store where an hour of downtime costs you thousands, the half-month credit you'd receive from a 98% uptime month isn't going to cover your actual losses. No hosting provider's SLA does.

What the DMIT SLA is actually good for: it's a signal of how seriously the company takes service quality. Providers who put specific compensation thresholds in their ToS are betting that they won't miss them. Providers who write vague uptime language don't have that same skin in the game.

For most use cases — web hosting with Chinese audiences, API servers, VPN endpoints, cross-border e-commerce backends — the combination of DMIT's 99% SLA guarantee and their no-overselling policy (they don't pack servers beyond capacity) means real-world performance tracks well with what's on paper.

If you need enterprise-grade four-nines or five-nines with SLA-backed compensation that actually covers business losses, you're looking at a different product category entirely. DMIT isn't it. But for the price points and use cases where DMIT makes sense, the SLA holds up.

👉 [Compare all DMIT plans and grab your plan](https://www.dmit.io/aff.php?aff=13832)

---

## One More Thing: IP Replacement Policy

Separate from the uptime SLA, DMIT has a documented IP replacement policy that's worth knowing.

If your IP gets blocked — in China or elsewhere — you can request a replacement. Free replacement is available every 15 days. After that window, it's $5 per change. For Premium and Eyeball profiles, the first connection is guaranteed accessible in all countries (force majeure excluded). Tier 1 IPs don't carry that guarantee.

The 3-day filing rule applies to SLA credits only, not IP replacements — those work on a different request track.

---

## FAQ

**Q: Does DMIT's SLA cover network routing quality, or just server availability?**

The SLA covers service availability — whether your server is reachable and operational. It doesn't specifically guarantee routing performance quality (e.g., latency targets or CN2 GIA route stability). Routing quality is addressed through product tier selection, not SLA mechanics.

**Q: If I'm below the 99% threshold, do I need to calculate my own uptime or does DMIT do it?**

You'll need to document the outage and submit a request. DMIT confirms it on their end. If confirmed as a qualifying event, the credit processes within one billing cycle. The 3-day filing window starts from when the outage occurs.

**Q: Does the SLA apply to Tier 1 plans the same way as Premium?**

Yes, the 99% SLA with the same compensation tiers applies across DMIT's product lines. The difference is what the SLA covers: Premium and Eyeball plans include IP accessibility guarantees that Tier 1 doesn't.

**Q: What's the refund policy if I want to leave before testing the SLA?**

DMIT offers a 3-day refund window for new orders. That's short — it's enough to run basic connectivity tests but not enough to evaluate long-term stability. Plan accordingly.

**Q: Are the promotional codes reliable, or do they expire without notice?**

The codes listed here come from DMIT's own product launch announcements. "Recurring" codes like LAX-EB-LAUNCH-NON-MONTHLY-RECURRING-20OFF are designed to apply indefinitely once activated — they don't expire after a billing cycle. However, availability changes, so verify at checkout before committing to an annual plan.

---

Straightforward takeaway: if you need a VPS with documented uptime accountability and China-optimized routing, DMIT's SLA structure is one of the more honest ones in this space. The 3-day claim window is the main procedural hurdle — set a reminder the moment you notice downtime, not a week later when you remember.

👉 [Start with DMIT — view all current plans and promotions](https://www.dmit.io/aff.php?aff=13832)
