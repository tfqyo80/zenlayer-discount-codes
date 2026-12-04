# Zenlayer discount code: which codes still work, why the same 2 vCPU server costs $27 with one and $21 with another, and what the monthly price leaves out (full price tables)

As of December 4, 2026, Zenlayer has no single code that discounts everything at the same rate. The codes that are actually live split into three tiers: **10% off every order** (uu889, scribeage), **30% off cloud servers** and **40% off S-series bare metal** (zjcp, limited-time until December 31). Each plan displays whichever is larger, the region's own promotion or your channel rate, and the two never stack.

The rest of this page covers the exact price for every plan Zenlayer publishes after each code, the traffic and bandwidth charges that sit outside those monthly figures, and the 34 locations you cannot open on your own.

> **Quick pick:** A light site or a jump box runs on the 1 vCPU / 1 GB plan at **$8.72/mo**, since the regional promotion already beats both codes. Anything with a real workload should start at 2 vCPU / 4 GB, where the 30% channel rate brings it to **$21/mo** instead of $27. If you need a whole physical machine, the 4-core / 16 GB S-series sits at **$139.20/mo** until December 31 and that price holds on renewal.
>
> 👉 [Check the live Elastic Compute price list on zenConsole](https://console.zenlayer.com/referral?referralCode=yCQu4S3U)

## The codes people are searching for, and what each one is worth

| Code | Discount | Status |
| --- | --- | --- |
| `zjcp` | 30% off cloud servers, 40% off S-series bare metal, 7折 (30% off) on other bare metal | Live, listed on Zenlayer's own channel page, ends December 31 |
| `uu889` | 10% off every order, bound to the account at sign-up | Live, on Zenlayer's channel page |
| `scribeage` | 10% off, entered at checkout | Live, on Zenlayer's channel page |
| `HAD` | 20% off, advertised by a third-party coupon site | Not confirmed anywhere on Zenlayer's pages, test it at checkout before relying on it |

The important detail is the rule underneath all of them. Every plan shows the better of two numbers: the promotion that region is already running, or your channel rate. They do not add up. That single rule explains why the same configuration carries two different prices depending on which link you arrive through.

Take the 2 vCPU / 4 GB plan. Through a 10% channel it reads $27/mo. Through the 30% channel it reads $21/mo. Same machine, same 20 GB NVMe system disk, same dedicated IPv4, $6/mo apart, or $72 over a year. Now look at the 1 vCPU / 1 GB plan: it reads $8.72 under both, because the region's own 44% promotion is better than either channel rate, and the platform applies that one.

Zenlayer's billing documentation adds a second limit: promo codes cannot be combined with term-based subscription discounts, and the highest available discount is the one applied. A three-month or annual commitment discount and a promo code are alternatives, not layers.

## Cloud server prices after each code

Every plan below includes a 20 GB NVMe system disk and one dedicated IPv4. Public traffic is metered separately by the gigabyte. Billing is per second, and the monthly figure is an estimate for 24×7 running, refreshed hourly.

| Plan | List price | With 10% code | With 30% code | Order |
| --- | --- | --- | --- | --- |
| 1 vCPU / 1 GB | $15.50/mo | $8.72/mo | $8.72/mo | [Open this plan](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |
| 2 vCPU / 4 GB | $30/mo | $27/mo | $21/mo | [Open this plan](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |
| 4 vCPU / 8 GB | $56/mo | $50.40/mo | $39.20/mo | [Open this plan](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |
| 8 vCPU / 16 GB | $108/mo | $97.20/mo | $75.60/mo | [Open this plan](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |
| 16 vCPU / 32 GB | $212/mo | $190.80/mo | $148.40/mo | [Open this plan](https://console.zenlayer.com/referral?referralCode=yCQu4S3U) |

Hourly rates track the same split: the 2 vCPU plan bills at $0.0375/h on the 10% channel and $0.0292/h on the 30% one.

## Bare metal prices after each code

Bare metal is a whole physical machine, no shared CPU. The price covers the chassis plus one dedicated IPv4; bandwidth is billed on top. The 40% S-series promotion applies to subscription mode, prepaid monthly, across 3 regions, 28 cities and 75 configurations, and the $3/mo IPv4 add-on gets the same discount.

| Plan | List price | With 10% code | With 30% / 40% code | Order |
| --- | --- | --- | --- | --- |
| 4 cores / 16 GB / 1×2TB SATA | $232/mo | $139.20/mo | $139.20/mo (40% off) | [Configure bare metal](https://console.zenlayer.com/bmc/server/create?referralCode=yCQu4S3U) |
| 10 cores / 64 GB / 2×960GB SSD | $662/mo | $595.80/mo | $463.40/mo | [Configure bare metal](https://console.zenlayer.com/bmc/server/create?referralCode=yCQu4S3U) |
| 16 cores / 64 GB / 4×480GB SSD | $682/mo | $613.80/mo | $477.40/mo | [Configure bare metal](https://console.zenlayer.com/bmc/server/create?referralCode=yCQu4S3U) |
| 20 cores / 192 GB / 2×960GB SSD | $892/mo | $802.80/mo | $624.40/mo | [Configure bare metal](https://console.zenlayer.com/bmc/server/create?referralCode=yCQu4S3U) |
| 32 cores / 768 GB / 4×960GB SSD | $1,132/mo | $1,018.80/mo | $792.40/mo | [Configure bare metal](https://console.zenlayer.com/bmc/server/create?referralCode=yCQu4S3U) |

The entry configuration is the one case where both routes land on $139.20: the 40% S-series promotion beats the 30% channel rate, so that is what you pay. On the larger boxes the channel rate wins.

Available images: Windows Server, CentOS, Debian, Ubuntu, Rocky, AlmaLinux.

Bare metal stock differs by city, and each city page lists only the configurations it currently has. Lowest starting prices after the discount, per month:

- **Americas:** Los Angeles $101.40, Miami $101.40, Chicago $107.40, Seattle $107.40, San Jose $113.40, Dallas $125.40, New York $125.40, São Paulo $149.40, Buenos Aires $167.40
- **Asia Pacific:** Ho Chi Minh City $107.40, Kuala Lumpur $119.40, Singapore $131.40, Jakarta $137.40, Hong Kong $143.40, Manila $143.40, Tokyo $155.40, Seoul $173.40, Karachi $215.40
- **Europe, Middle East, Africa:** Amsterdam $119.40, Madrid $119.40, Frankfurt $131.40, London $137.40, Istanbul $143.40, Milan $143.40, Helsinki $155.40, Johannesburg $239.40, Dubai $245.40

Those are entry prices for the smallest box in each city, not the price of the 32-core machine.

## What the monthly figure does not include

The monthly price equals compute, a 20 GB NVMe system disk and one dedicated IPv4. Public traffic on cloud servers is billed per GB on top, and bare metal bandwidth is billed separately from the monthly figure. If you are moving tens of terabytes a month, the networking line can rival the instance line, and it is the number the price table on any landing page will not show you.

Two more billing details matter if you are comparing against a flat-rate host. Charging starts when an instance actually reaches Running status, not when you place the order, and it is metered by the second, so a machine you destroy after 40 minutes costs 40 minutes. Zenlayer's billing docs also state that resources ordered on zenConsole are non-refundable, while subscription services can be cancelled and stay live until the end of the billing cycle. Size the first order small and grow, rather than booking a year of 32 cores on a guess.

👉 [See what each size costs before you commit](https://console.zenlayer.com/referral?referralCode=yCQu4S3U)

## 23 locations you can open yourself, 34 you cannot

Zenlayer lists 59 locations available for resale. Twenty-three can be deployed self-serve straight from the plans above: Ho Chi Minh City, Hanoi, Hong Kong, Jakarta, Kuala Lumpur, Manila, Mumbai, Singapore, Frankfurt, Istanbul, Marseille, Riyadh, Bogotá, Buenos Aires, Dallas, Lima, Los Angeles, Mexico City, Miami, Santiago, São Paulo and Washington D.C. among them.

The other 34 run on the Virtual Machine platform and need the permission enabled on your account before you can deploy: Tokyo, Seoul, Sydney, Paris and New York are the ones people ask about most. London appears with both flags in the location list, so confirm it at order time rather than assuming it behaves like Frankfurt.

This matters for planning, not just for browsing. If your users are in Japan and you signed up expecting to click Tokyo and go, you will spend the first day of the project in a support thread. Ask for the location to be enabled on your account before you need it in production.

## How to apply the code, and what to do when it does not take

1. Sign up for zenConsole with email, Google, GitHub or Microsoft, and complete the account profile as a company or individual.
2. Pick the plan, region and billing term. For bare metal you can filter locations by On Sale, High Availability, AMD or GPU.
3. On the order page, look at the Summary panel on the right and click **Apply Promo Code**.
4. Paste the code and click **Redeem**.
5. Check that the order total actually dropped before you confirm. If the number did not move, the code did not apply.
6. Agree to the customer agreement and click **Confirm Order**.

Payment options are credit card, PayPal and Alipay online, with wire transfer as an offline route. Balances are held in USD, and unused balance can be withdrawn by ticket or by emailing support.

If a code fails: strip any trailing space from the paste, confirm the code covers the service and location you selected, check the promotion window, refresh the page or sign out and back in, then contact support with the order details. Stacking several codes is not something Zenlayer commits to, so treat any combination as one code plus whatever the region already offers.

## Codes and promotions that are no longer live

Search results are still full of the Black Friday offer: top up $100, receive $50 in credit, plus a $25 rebate on a new account's first order, plus a 30% channel discount. That campaign ran from November 2 to December 3 and closed yesterday. It is a reasonable guide to what Zenlayer tends to run around major sales, and nothing more than that today.

The 65%-off cloud server promotion circulating from May 2026, with an extra 15% code, is also out of date. It does not match what the current pages show: the deepest cloud discount on the price list right now is 44% on the 1 vCPU plan, with 30% on everything else.

The `HAD` 20% code on HostAdvice falls into a third category. A coupon site lists it alongside a dozen 20%-off Zenlayer services, and Zenlayer's own channel pages show nothing at that rate. Try it at checkout if you like. Do not build a budget around it.

## Which plan to actually order

- **A single site, a proxy, a monitoring box:** 1 vCPU / 1 GB at $8.72/mo. The regional promotion already covers it and no code improves on that.
- **A small app with a database:** 2 vCPU / 4 GB at $21/mo through the 30% channel rate. This is the plan where choosing the right code matters most, at $6/mo against the 10% route.
- **Production traffic with real concurrency:** 4 vCPU / 8 GB at $39.20/mo. Going higher only pays if you know you need the cores.
- **Workloads that hate noisy neighbours, or licensing tied to physical cores:** the 4-core / 16 GB S-series at $139.20/mo, or the 16-core / 64 GB at $477.40/mo if you are consolidating several VMs.
- **Tokyo, Seoul, Sydney, Paris or New York:** confirm the location is enabled on your account first, then choose the size.

Before you confirm any order, check three things: an estimate of monthly egress in gigabytes, whether your city actually has the configuration in stock, and the December 31 end date on the S-series 40% promotion. Renewal pricing on the channel rate holds, so the number you see is the number you keep paying.

👉 [Start with the current Elastic Compute pricing on zenConsole](https://console.zenlayer.com/referral?referralCode=yCQu4S3U)
