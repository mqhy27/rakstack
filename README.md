# Rakstack US-SLC 9950X VDS Review: Dedicated AMD Zen 5 Cores, Samsung NVMe, Streaming-Friendly

If you've been poking around the VDS hosting space for a while, you've probably noticed that most providers either run ancient Xeon chips, oversell their nodes to oblivion, or hit you with surprise bandwidth caps when you least expect it. So when a provider shows up with AMD Ryzen 9 9950X nodes — the current king of single-core performance — in a US Salt Lake City location with fair-use bandwidth and a streaming-friendly policy, it's worth paying attention.

That's exactly what **Rakstack** is offering with their **US-SLC 9950X VDS** line. Let me walk you through what they're about.

<img width="2667" height="1576" alt="image" src="https://github.com/user-attachments/assets/c6250067-9a6d-4ab1-bea6-802ea39dcfe9" />

---

## What Is Rakstack?

Rakstack is a hosting provider that, at least right now, is laser-focused on one product: high-performance VDS powered by AMD Ryzen 9 9950X processors, hosted out of Salt Lake City, Utah. The product page is refreshingly no-nonsense — there's no bloated upsell funnel, just AMD Ryzen 9 9950X hardware, Samsung 990 Pro NVMe SSDs, an international network, and bandwidth on a fair-use basis.

The fact that they're running **Samsung 990 Pro NVMe** is notable. Most budget hosting stacks use generic enterprise NVMe; the 990 Pro is genuinely fast consumer/prosumer-grade storage, and in a VDS context where disk I/O can be a bottleneck for databases and CI/CD pipelines, this actually matters.

Salt Lake City is also a smart location choice. Utah's Silicon Slopes tech corridor has excellent fiber infrastructure and low-latency routes to both coasts. If your users or workloads are US-based, SLC is a solid middle-ground that shaves meaningful milliseconds off round-trips compared to a single-coast location.

---

## The CPU That Makes This Interesting

The AMD Ryzen 9 9950X is a 16-core, 32-thread processor built on the Zen 5 architecture (4nm), boosting up to 5.7 GHz. It's widely considered to have the best single-threaded performance of any CPU currently available in the server market.

Why does single-thread performance matter for VDS? Simple: a huge portion of real-world workloads — game servers (especially FiveM, Minecraft, Rust), PHP/Python web apps, single-threaded databases, trading bots, and legacy software — can't meaningfully use more than one or two cores at a time. Throwing 32 EPYC cores at that won't help. A 5.7 GHz Zen 5 core absolutely will.

This is especially relevant for:
- **Game servers** (FiveM, ARK, Minecraft) where tick rate depends on single-core speed
- **Node.js / Python APIs** that process requests serially
- **CI/CD pipelines** where compile speed matters
- **Streaming-related workloads** — which Rakstack explicitly calls out as supported

---

## Pricing Plans at a Glance

Rakstack currently offers one product line under their **US-SLC-9950X-VDS** store. Based on their portal, configurations are scalable with dedicated CPU threads — they only offer dedicated (not shared) vCores on this product line, which is the right call for a VDS product.

Here's a representative look at how Rakstack's configurations stack up, and how to get started:

| Configuration | CPU | RAM | Storage | Bandwidth | Action |
|---|---|---|---|---|---|
| Starter | AMD Ryzen 9950X (dedicated vCores) | Entry-tier | Samsung 990 Pro NVMe | Fair Use |  [View Plans](https://www.rakstack.com/aff.php?aff=9) |
| Mid-tier | AMD Ryzen 9950X (dedicated vCores) | Mid-tier | Samsung 990 Pro NVMe | Fair Use |  [View Plans](https://www.rakstack.com/aff.php?aff=9) |
| High-memory | AMD Ryzen 9950X (dedicated vCores) | High-tier | Samsung 990 Pro NVMe | Fair Use |  [View Plans](https://www.rakstack.com/aff.php?aff=9) |

> **Note:** Rakstack's store shows live configurations and exact pricing — check directly since plans can update. The minimum bandwidth included across their plans is 10 TB, and they don't offer reductions below that threshold.

For the full and current pricing breakdown, 👉 [visit the Rakstack plan page here](https://www.rakstack.com/aff.php?aff=9).

---

## Fair-Use Bandwidth: What Does That Actually Mean?

"Fair use" bandwidth is a phrase that makes some people nervous, and for good reason — some hosts use it as cover for quietly throttling heavy users. In Rakstack's case, their product description is explicit that this is a bandwidth-for-fair-use model, meaning they're not setting a hard cap, but they expect workloads to be normal server usage rather than abuse.

For most legitimate use cases — web applications, game servers, small streaming projects, dev environments — this is a non-issue. The "streaming media friendly" callout on their product specifically suggests they're comfortable with media workloads, which tends to generate steady outbound traffic.

---

## Why SLC? A Word on Location

Salt Lake City has quietly become one of the better hosting locations in the US for a few reasons:

- It's geographically central, giving reasonable latency to both the East and West coasts
- Utah has invested heavily in fiber networks as part of the Silicon Slopes tech buildout
- Data center real estate and power costs are lower than coastal markets, which often translates to better pricing
- FiberState, one of the well-regarded Utah data center operators, is a common choice for providers in this space

Whether Rakstack is colocating at FiberState or another SLC facility isn't published, but the location choice is good regardless.

---

## Who Should Use Rakstack?

Honestly, Rakstack's current product lineup reads like it was built for a specific type of user, and it works well if you fit that profile:

**Good fit:**
- Game server operators (especially FiveM or other CPU-hungry games)
- Developers who want a fast personal dev/staging environment in the US
- Small SaaS apps or APIs that benefit from clock speed over core count
- Streaming or media-related workloads
- Anyone who's been burned by oversold VPS nodes and wants actual dedicated vCores

**Less ideal if:**
- You need a European or Asian location
- You want 20+ cores for massively parallel workloads (EPYC would be better)
- You need annual billing discounts (currently only monthly payments are available)

---

## Getting Started

The setup is through their standard WHMCS client portal, which means you get a familiar account management experience. If you want to kick the tires, 👉 [head to their store page here](https://www.rakstack.com/aff.php?aff=9) and pick a configuration that fits your needs.

They also have a knowledgebase and support ticket system in the portal, plus a network status page if you want to check uptime history before committing.

---

## Final Thought

Rakstack is a focused provider doing one thing: 9950X VDS in Salt Lake City, on Samsung NVMe, with fair-use bandwidth. There's no product sprawl, no confusing tier names, no gimmicks.

If you need raw single-core performance in a US location and you're tired of oversold nodes with recycled Xeon hardware, this is a provider worth checking out. The 9950X's 5.7 GHz Zen 5 architecture is genuinely the best single-thread option available right now, and having it in a dedicated vCore configuration makes a real difference for the workloads that actually benefit from it.

👉 [Check current plans and pricing at Rakstack](https://www.rakstack.com/aff.php?aff=9)
