# Low-cost hosting for Clip storage and inference

Research for issue #5 (part of the map in #1). Pricing was checked on **2026-12-11** against the official pricing pages linked in each section. Prices change often, so check them again before you commit to a provider.

## Assumptions

- **Volume:** about 50 Clips/month (a few dozen). A handful of Players.
- **Clip size:** 10-30 s, 20-80 MB as uploaded from a phone. That is roughly **1-4 GB of new Clips per month** if they are kept as uploaded.
- **Analysis per Clip:** pose estimation plus ball detection over about 300-900 frames. The numbers below are my own working estimates, not measured. On a CPU container, about 1-3 min of 2 vCPU / 4 GiB. On a small GPU (T4/L4), about 20-40 s of model time plus 30-60 s of cold start. #1 has not settled the CV approach yet, so treat these as order-of-magnitude figures.
- **Budget:** under about $20/month, with free tiers preferred.

## 1. Clip object storage and egress

| Option | Free allowance | Beyond free | Egress | Notes |
|---|---|---|---|---|
| **Cloudflare R2** ([pricing](https://developers.cloudflare.com/r2/pricing/)) | 10 GB-month Standard storage, 1M Class A ops, 10M Class B ops per month | $0.0185/GB-month Standard (was $0.015; existing PAYG subscriptions keep $0.015 until 2027-03-15) | **Free for every storage class** | S3-compatible API, so presigned PUT URLs work for direct browser upload. |
| **Supabase Storage** ([pricing](https://supabase.com/pricing)) | 1 GB file storage and 5 GB egress (Free plan) | Pro plan from $25/month | 5 GB on the Free plan | **The Free plan caps uploads at 50 MB per file, which is below our 80 MB upper bound.** Free projects are paused after 1 week of inactivity. |
| AWS S3 / Azure Blob | Not checked in detail | About $0.02/GB-month in both clouds | Both charge for internet egress | Egress fees make these strictly worse than R2 for a video app. |

**Arithmetic.** At 50 Clips × 50 MB, storage grows by about 2.5 GB/month, so R2's free 10 GB lasts about 4 months. After that, each extra 10 GB costs about $0.19/month. Storage costs almost nothing, but it is worth deciding on a retention policy (the "Video privacy & retention" item in #1). For example, you could delete or downscale the raw Clip after analysis and keep only the Contact Frame and a small preview. Playback through R2 costs nothing in egress.

**Pick: Cloudflare R2.**

## 2. Per-Clip inference

| Option | Price (official) | Free allowance | Estimated cost for 50 Clips/month |
|---|---|---|---|
| **Modal** ([pricing](https://modal.com/pricing)) | T4 $0.000150/s, L4 $0.000206/s, A10 $0.000275/s. CPU $0.0000131/core/s, memory $0.00000222/GiB/s | **$30/month of free credits** on Starter ($0 base) | About 90 s × T4 ≈ $0.014 per Clip, plus CPU and memory, so **about $1/month, covered by the credits**. Scales to zero. Python-native. |
| **Google Cloud Run (CPU)** ([pricing](https://cloud.google.com/run/pricing)) | Billed per vCPU-s and GiB-s | Request-based billing: **180,000 vCPU-s, 360,000 GiB-s, 2M requests per month**. Instance-based billing and Jobs: 240,000 vCPU-s and 450,000 GiB-s | 2 vCPU × 180 s × 50 = 18,000 vCPU-s, and 4 GiB × 180 s × 50 = 36,000 GiB-s. Both are **about 10% of the free tier, so $0**. |
| Google Cloud Run (L4 GPU) | L4 $0.0001867/s (non-zonal redundancy) | No free GPU allowance | Under $1/month, but GPU quota and a billing account are required. |
| **Azure Container Apps (Consumption)** ([pricing](https://azure.microsoft.com/en-us/pricing/details/container-apps/)) | Billed per vCPU-s and GiB-s | **180,000 vCPU-s, 360,000 GiB-s, 2M requests per month** per subscription | Same as Cloud Run: **$0** for CPU-only. Serverless GPU (T4/A100) prices were not shown on the page. |
| **RunPod Serverless** ([pricing](https://www.runpod.io/pricing)) | 16 GB GPUs $0.58/hr, 24 GB (L4/A5000/3090) $0.75/hr | No free credits mentioned | About 90 s × $0.75/hr ≈ $0.02 per Clip, so **about $1/month**. |
| **Replicate** ([pricing](https://replicate.com/pricing)) | CPU $0.000100/s, T4 $0.000225/s, L40S $0.000975/s | None mentioned | Cheap per run, but **private models are billed for setup and idle time** as well as processing, which hurts at low volume. Not recommended. |
| **Home machine** | $0 compute, plus electricity | n/a | $0, but uptime depends on the machine being on. It needs a pull-based worker (for example polling a jobs table or queue) so that nothing inbound is exposed. Fine for development and demos, but a weak story for a portfolio app that should "just work". |

**Takeaways**

- At this volume, **every option is free or close to it**. The deciding factors are cold start, developer experience and Python-friendliness, not price.
- CPU-only analysis on Cloud Run or Azure Container Apps stays inside the free grants with a lot of headroom. This is the simplest choice if the CV models (for example MediaPipe/RTMPose-style pose estimation plus a small YOLO for the ball) run acceptably on CPU. A 1-3 minute wait is acceptable for upload-then-analyze.
- **Modal** is the easiest serverless GPU at this scale: the $30/month credits cover far more than 50 Clips, it scales to zero, and the worker is plain Python. It is a good fallback if CPU inference turns out to be too slow, or the primary choice if GPU models are needed.

## 3. Web app and API hosting

| Option | Free allowance | Notes |
|---|---|---|
| **Cloudflare Pages** ([limits](https://developers.cloudflare.com/pages/platform/limits/)) | Free plan: 500 builds/month, 20,000 files per site, no bandwidth limit listed | Static React SPA. Same account as R2. |
| **Vercel Hobby** ([pricing](https://vercel.com/pricing)) | $0. 100 GB/month Fast Data Transfer | Fine for the React front end. |
| **Azure Static Web Apps (Free)** ([pricing](https://azure.microsoft.com/en-us/pricing/details/app-service/static/)) | 100 GB bandwidth per subscription, 2 custom domains per app | Good fit if the API also goes on Azure. |
| **.NET API on Cloud Run or Azure Container Apps** | The same free grants as in section 2 (shared with the worker if both are in one project or subscription) | Containerized ASP.NET Core with scale to zero. A light API uses only a sliver of the grant. Cold start for .NET is a few seconds, which native AOT or ReadyToRun can reduce. |
| **Azure App Service F1** ([pricing](https://azure.microsoft.com/en-us/pricing/details/app-service/linux/)) | Free tier: shared CPU, **60 CPU minutes/day**, 1 GB RAM, 1 GB storage | Runs .NET natively. Enough for a demo API. B1 pricing was not shown on the page. |
| **Fly.io** ([pricing](https://docs.fly.io/about/pricing)) | $1 credit with no card, and "$5 of usage every month once you add a card" | shared-cpu-1x 256 MB $2.19/month, 512 MB $3.69/month, 1 GB $6.70/month (always on). Stopped machines cost $0.15/GB/month of rootfs. |
| **Railway** ([pricing](https://railway.com/pricing)) | Free plan $5/month of usage credits. Hobby $5/month including $5 of usage | vCPU $0.00000772/s (≈$20/vCPU-month), RAM $0.00000386/GB-s (≈$10/GB-month). An always-on 0.5 vCPU / 512 MB is about $15/month, so free only if usage is very light. |

## 4. Database (accounts and Clip history)

| Option | Free allowance | Notes |
|---|---|---|
| **Neon** ([pricing](https://neon.com/pricing)) | 1 GB/project (20 GB account total), **100 CU-hours/project/month**, scale to zero after 5 min (always on, cannot be disabled), wakes in a few hundred ms | Plain Postgres, so it works with EF Core through Npgsql. When CU-hours run out, compute pauses until the next period. Data is **not** paused for inactivity. |
| **Supabase Postgres** ([pricing](https://supabase.com/pricing)) | 500 MB database, shared CPU / 500 MB RAM | **Free projects pause after 1 week of inactivity.** That is a real risk for a portfolio app nobody visits for a week. |

Clip history rows are tiny, so 0.5-1 GB is effectively unlimited for this project. **Pick: Neon.**

## 5. Managed auth

| Option | Free allowance | Notes |
|---|---|---|
| **Clerk** ([pricing](https://clerk.com/pricing)) | Hobby: **50,000 monthly retained users per app**, no card needed, prebuilt React sign-in/up and profile UIs, fixed 7-day session lifetime | Best React developer experience. The .NET API validates Clerk JWTs with standard JWT bearer middleware. |
| **Microsoft Entra External ID** ([pricing](https://www.microsoft.com/en-us/security/pricing/microsoft-entra-external-id)) | **First 50,000 MAU free** (Basic tier) | Most .NET-native option (Microsoft.Identity.Web, MSAL React). Setup is heavier than Clerk's. |
| **Auth0** ([pricing](https://auth0.com/pricing)) | Free: up to 25,000 MAU, 1 custom domain (needs card verification), 1-day log retention | Solid, but no advantage here. |
| **Supabase Auth** ([pricing](https://supabase.com/pricing)) | 50,000 MAU on the Free plan | Tied to a Supabase project, which is subject to the 1-week inactivity pause. |

All of them are free at Coach's scale. Choose based on developer experience and stack fit.

## Combined setups

### A. Cloudflare + Google Cloud Run + Neon + Clerk (recommended)

- React SPA on **Cloudflare Pages**. Clips in **R2**, uploaded directly from the browser through presigned URLs that the API issues.
- **.NET API** and **Python analysis worker** as two containers on **Cloud Run** (the worker could be a Cloud Run Job or a service triggered by the API). Both scale to zero.
- **Neon** Postgres. **Clerk** for auth.
- **Estimated cost: $0/month** for the first months. After about 4 months, R2 storage beyond 10 GB costs pennies, unless a retention policy keeps it under 10 GB. A Google billing account (card) is required even when usage stays within the free tier.
- If CPU inference turns out to be too slow, swap the worker for **Modal** (GPU). The cost stays about $0 because of the $30/month credits.

### B. All-Azure, the most .NET-native option

- **Azure Static Web Apps (Free)** for the React SPA. **Azure Container Apps (Consumption)** for the .NET API and the Python worker (180k vCPU-s free per month). **Entra External ID** for auth (50k MAU free).
- Storage: **R2** is still the best choice because egress is free. Azure Blob also works, but it bills egress.
- Database: **Neon**. Azure's own free database offers were not checked here.
- **Estimated cost: about $0-2/month.** This is the most coherent setup if the portfolio story is "a .NET on Azure developer". The trade-off is more setup work, mainly the Entra configuration.

### C. Supabase all-in-one plus Modal, the fastest to build

- **Supabase** for Postgres, Auth and Storage, **Modal** for inference, and **Vercel** or Cloudflare Pages for the SPA. The .NET API becomes thin or optional.
- **Estimated cost: $0** on the Free plan. However, the 50 MB per-file upload cap (some Clips will exceed it), 1 GB of storage (about 20 Clips) and the **1-week inactivity pause** make the Free plan a poor fit. Supabase Pro at $25/month breaks the budget.
- **Not recommended**, unless Clips are compressed on the client to well under 50 MB and the inactivity pause is acceptable.

## Recommendation

Go with **Setup A**: Cloudflare Pages + R2, a .NET API and a Python worker on Cloud Run, Neon, and Clerk. It costs **$0/month** at a few dozen Clips, and the only cost that grows over time is storage at about $0.19 per 10 GB-month beyond R2's free 10 GB. R2's free egress is the most important single fact for a video app. Keep **Modal** as the GPU escape hatch if CPU analysis is too slow, since its $30/month credits cover this volume many times over. If a stronger Azure story matters more than simplicity, Setup B costs about the same.

## Open points for other tickets

- Run real CPU-vs-GPU timings once the CV approach is chosen. The per-Clip figures above are estimates.
- A retention and downscaling policy for raw Clips (privacy ticket) keeps R2 inside its free tier indefinitely.
- The pipeline shape (queue vs. direct trigger from the API to the worker) affects whether Cloud Run Jobs, Pub/Sub, or a simple polling worker is the right choice.
- Not checked: the exact Cloud Run L4 GPU quota process, the Azure serverless GPU price (shown as a placeholder on the page), and Azure B1 and Static Web Apps Standard prices (also shown as placeholders).
