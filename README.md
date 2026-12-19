# How much does RunPod cost: per-hour GPU rates, the Serverless vs Pod math, storage fees nobody budgets for, and what a real month runs

RunPod costs anywhere from **$0.16/hour** (RTX A5000 on Community Cloud) to **$9.29/hour** (B300 on Secure Cloud) for on-demand Pods, billed by the second with no data transfer fees. Most single-GPU work lands between $0.34 and $2.89 an hour. The hourly rate is only part of the bill, though. Three other costs sneak in: storage that keeps billing after your Pod stops, a prepaid credit balance that halts everything at $0, and Serverless rates that run 34% to 64% above Pod rates for the same card.

> **Quick answer for most readers:** occasional experiments → a Community Cloud Pod (an RTX 4090 is $0.34/hr). Production or anything handling real data → a Secure Cloud Pod (the same 4090 is $0.89/hr). Bursty inference traffic → Serverless flex workers, which scale to zero between requests. 👉 [Check current Pod prices on RunPod's pricing page](https://www.runpod.io/pricing?ref=9vs4cwnv) before you budget, because rates have moved several times in recent months.

## Pod prices: Community Cloud vs Secure Cloud

RunPod is a GPU cloud that rents compute by the second, with no subscriptions and no free tier. Every Pod price depends on which cloud you deploy on. Community Cloud runs on partner and peer-to-peer hosts and is cheaper on every card. Secure Cloud runs in T3/T4 data centers and is what RunPod's own docs recommend for production and sensitive data.

| GPU | VRAM | Community Pod | Secure Pod | Serverless flex |
| --- | --- | --- | --- | --- |
| RTX A5000 | 24 GB | $0.16/hr | $0.27/hr | $0.75/hr |
| RTX 4090 | 24 GB | $0.34/hr | $0.89/hr | $1.34/hr |
| RTX 5090 | 32 GB | $0.69/hr | $1.39/hr | $1.89/hr |
| RTX A6000 | 48 GB | $0.33/hr | $0.69/hr | $1.22/hr |
| L40S | 48 GB | $0.79/hr | $1.09/hr | $1.89/hr |
| A100 PCIe | 80 GB | — | $2.09/hr | $2.99/hr |
| A100 SXM | 80 GB | $1.39/hr | $2.19/hr | $2.99/hr |
| RTX Pro 6000 | 96 GB | $1.69/hr | $2.69/hr | $3.69/hr |
| H100 PCIe | 80 GB | $1.99/hr | $2.89/hr | $5.89/hr |
| H100 NVL | 94 GB | — | $3.19/hr | — |
| H100 SXM | 80 GB | $2.69/hr | $4.39/hr | $5.89/hr |
| H200 | 141 GB | $3.59/hr | $5.29/hr | $6.99/hr |
| B200 | 180 GB | $5.98/hr | $8.99/hr | $12.19/hr |
| B300 | 288 GB | $6.94/hr | $9.29/hr | $13.99/hr |

On-demand Pod rates from RunPod's pricing page (stamped "Updated December 3, 2026"), cross-checked against RunPod's FAQ and docs in early December 2026. Serverless flex rates are the per-hour equivalents of the per-second worker billing. An em dash means no published price for that cell; availability also varies by region, and the pricing page has a Community/Secure toggle that changes every number on it, so confirm the view before you deploy.

Two trades at the same price are worth knowing before you pick:

- **$2.69/hr buys either an H100 SXM on Community Cloud or an RTX Pro 6000 on Secure Cloud.** If your model fits in 96 GB on one card and reliability matters to you, the Pro 6000 on Secure Cloud is the better pick, since Community reliability isn't guaranteed.
- **$0.89/hr buys an RTX 4090 on Secure Cloud, while an A6000 on Community Cloud costs $0.33/hr.** If your workload tolerates occasional interruptions, the Community card is less than half the price for the same 24 GB class of work.

The FAQ quote that anchors the top end: RunPod rents the H100 SXM at $4.39/hr on Secure Cloud, "billed per second with no commitment."

## What a month actually costs

Monthly totals are list price times hours, storage excluded. At 176 GPU-hours (8 hours a day, 22 working days):

| GPU | Community Cloud | Secure Cloud |
| --- | --- | --- |
| RTX 4090 | $59.84 | $156.64 |
| RTX Pro 6000 | $297.44 | $473.44 |
| H100 SXM | $473.44 | $772.64 |

An H100 SXM Pod running a full month (720 hours) comes to $3,160.80 at the Secure Cloud rate. For specific jobs, RunPod's own cost examples from November 2026: fine-tuning a 7B model with LoRA on an RTX 4090 for 3 hours is $2.07; a 13B fine-tune on an A100 PCIe for 6 hours is $8.34; a full fine-tune of a quantized 70B on an H100 SXM for 24 hours is $71.76; batch inference on 100,000 requests through L40S Serverless is about $7.00.

Plug your own usage into those numbers and you have your real budget. The main lever is matching VRAM to model size: renting an 80 GB card for a job that fits in 24 GB is the most common avoidable overspend, and quantizing a 70B model to 4-bit can pull it down from a multi-card setup to a single card, which changes the hourly rate more than any other decision.

## The costs that don't show up in the hourly rate

**Storage.** This is the one that surprises people. Storage has five tiers:

| Storage type | Rate | Billed when |
| --- | --- | --- |
| Container disk | $0.10/GB/month | Pod running |
| Volume disk, running | $0.10/GB/month | Pod running |
| Volume disk, stopped | **$0.20/GB/month** | Doubles once the Pod stops |
| Network storage, under 1 TB | $0.07/GB/month | Hourly, continues while Pod is stopped |
| Network storage, over 1 TB | $0.05/GB/month | Hourly |
| Network storage, high-performance | $0.14/GB/month | Hourly |

A 200 GB volume disk sitting on a stopped Pod costs $40 for that month. A 500 GB one costs $100. The same 200 GB on standard network storage costs $14. When a Pod stops, the GPU charge and the container disk charge both stop, but the volume disk keeps billing at double the running rate. If you need files between sessions, move them to a network volume (they persist independently of compute) or download them. Note that network volumes for Pods are only available on Secure Cloud, and RunPod's docs explicitly say the platform isn't designed for long-term storage, so back up anything critical elsewhere.

**The $0 balance rule.** RunPod is prepaid. You need at least one hour's worth of credit for your chosen configuration before an on-demand Pod will start. When your balance hits $0, all running Pods stop, and Pods without a network volume are terminated with data unrecoverable. A Pod with a network volume keeps its data, but storage charges keep accruing, and if the balance stays at $0 long enough, even the network volume can be terminated. Two settings fix most of this: enable low-balance notifications (daily email below your threshold) and turn on auto-pay in the billing page.

**The spend limit.** New accounts default to $80/hour across all resources. Plenty for a single GPU, but a multi-GPU H100 or B200 setup hits that fast until your usage tier rises automatically or support raises it.

**Serverless billing quirks.** Cold starts are billed, including the time the handler spends loading a model into GPU memory. Idle time is billed too, up to the idle timeout, which defaults to 5 seconds before a worker scales down. Also worth knowing: credits are non-refundable once deposited, there's no free tier, no spot instances, and the old savings plans are no longer sold. You can start with as little as $10 to evaluate.

## Pods or Serverless: the break-even point

Serverless flex workers cost more per running hour than the same card as a Pod, but they scale to zero when no requests come in. The break-even is the fraction of Pod hours your worker is actually busy:

- **H100 SXM:** Pod $4.39/hr, Serverless $5.89/hr → Serverless wins if your worker is busy **less than about 75%** of the hours an always-on Pod would run (4.39 ÷ 5.89).
- **96 GB tier:** Pod $2.69/hr, Serverless $3.69/hr → break-even around **73%** busy.
- **RTX 4090:** Pod $0.89/hr, Serverless $1.34/hr → break-even around **66%**.

Spiky inference traffic, where the endpoint sits at zero overnight and ramps when requests arrive, clears that bar easily. A batch job running all day does not; for steady workloads, a Pod or a discounted Active worker (24/7, pricing through sales) is cheaper. For a sense of scale, a small 24 GB Serverless endpoint doing about 2 hours of worker time per day costs roughly $45/month and nothing while idle.

## Community Cloud vs Secure Cloud: the part recent reviews keep flagging

Community Cloud is the reason RunPod's low-end prices look so aggressive, but it runs on peer-to-peer hosts with variable reliability, and RunPod has stopped accepting new Community hosts. Existing capacity stays available, but the fleet is not something to build a production plan around. Secure Cloud runs in RunPod-operated T3/T4 data centers with network isolation, and it's the option backed by the company's ISO/IEC 27001:2022 certification, SOC 2 Type II, and a 99.99% uptime SLA on enterprise agreements. If your workload handles customer data or needs to be up reliably, pay the Secure Cloud rate.

One more thing before you budget: Secure Cloud rates have been adjusted repeatedly. RunPod raised Secure Cloud Pod prices four times between September and December 2026, then cut the B300 Pod price on December 3. Whatever number you write into a spreadsheet today, verify it on the live page. 👉 [See today's Secure Cloud and Community rates on RunPod's pricing page](https://www.runpod.io/pricing?ref=9vs4cwnv)

## Other RunPod products, briefly

- **Clusters** for multi-GPU training, priced per GPU-hour: A100 SXM $2.15, H100 SXM $4.79, H200 SXM $6.35, B200 $9.59, B300 $10.79, up to 64 GPUs with no commitments. Reserved Clusters (1–12+ months) have no published prices; it's contact-sales only.
- **Public Endpoints**, the hosted model API, bills per output: FLUX.1[dev], for example, is $0.02 per megapixel.

## Who RunPod isn't for

Honest limits, since they're decision-relevant: no free tier, no spot pricing, prepaid credits that don't refund, and storage that isn't a backup system. If one of those is a dealbreaker, alternatives exist, each with a different trade:

- **Vast.ai** runs a marketplace with supply-and-demand pricing across 68+ GPU types, billed per second. Better for hunting the lowest hourly price, with the variance that implies.
- **Lambda** publishes flat rates for H100 and B200 instances and sells 1-Click Clusters from 16 to 2,000+ GPUs, if you want fixed prices over marketplace ones.
- **Modal** bills per second and never charges for idle resources, with $30/month of free compute on its Starter plan, if pure Serverless is all you need.
- **CoreWeave** targets large enterprise deployments (think GB200 NVL72 systems) with on-demand and spot pricing.

And the buy-vs-rent question in one sentence: a single-GPU workstation starts around $5,500 and an 8-GPU HGX system can exceed $350,000 before power, cooling, and maintenance, and most people overestimate their utilization by 2–3x, so ownership only wins for near-continuous multi-year use.

## The decision, condensed

- **Testing and experiments a few hours a week** → Community Cloud Pod, per-second billing, from $0.16/hr.
- **Production, training runs you can't lose, or customer data** → Secure Cloud Pod, from $0.27/hr, with a network volume attached from day one.
- **Inference with unpredictable traffic** → Serverless flex, which scales to zero, as long as your busy time stays under roughly 70–75% of always-on hours.
- **Steady all-day workloads** → a Pod, not flex Serverless.

Before you deploy, do two things: confirm the Community/Secure toggle on the pricing card matches what you intended to buy, and set up low-balance alerts plus auto-pay so a $0 balance can't quietly delete an unattached Pod. 👉 [Open RunPod's pricing page and price your configuration](https://www.runpod.io/pricing?ref=9vs4cwnv)
