# AWS Costs: sigit.cloud

Personal notes on what this account costs, why, and how to lower it. Not part of the website.

Last updated: 2026-12-29.

Sources:
- The billing export (Month, Service, Cost USD), covering 2025-11 to early 2026-12.
- Cost Explorer and resource checks run in CloudShell on 2026-12-29.

## Summary

- Normal month before cleanup: about **$1.30 to $1.70**.
- Every November: plus **$26.00** for the domain renewal (Amazon Registrar).
- Last 12 full months (2025-12 to 2026-11): about **$43.40** total.
- **Done on 2026-12-29:**
  - deleted an unused hosted zone for an old domain (saves $6/year)
  - deleted the old EFS file system
  - compressed the site's static images
  - added 1-year browser caching for images (live and checked)
  - set a $5/month budget alert and Cost Anomaly Detection
- Expected normal month from January 2027: about **$1.20**, mostly Amplify data transfer ($0.60 to $0.80) and Route 53 ($0.51). That's about $40/year with the domain.

## Progress log

| Date | Change | Effect |
|---|---|---|
| 2026-12-29 | Created AWS Budget `sigit-cloud-monthly-5usd`: $5/month, email alerts at actual 80% ($4), actual 100% ($5), and forecast above 100% | Free. Expect alerts every November from the $26 domain renewal. |
| 2026-12-29 | Set up Cost Anomaly Detection: monitor `sigit-cloud-services` (type DIMENSIONAL, by SERVICE) with subscription `sigit-cloud-daily-anomalies`, which sends a daily email when one service's cost impact is $0.50 or more | Free. The threshold is $0.50 because December's Amplify jump was about $0.60 above normal. The monitor needs time to learn normal spending and may not flag changes this small, so the budget remains the main alert. |
| 2026-12-29 | Deleted an unused Route 53 hosted zone for an old domain | Saves $0.50/month ($6/year) from January 2027. The domain had no name servers on the public internet, and its records pointed to an old Wix site. A backup of its records was saved in the CloudShell home folder, which CloudShell deletes after 120 days without use. |
| 2026-12-29 | Deleted an old EFS file system (1 MB, created 2018) and its 6 mount targets | Saves about $0.0036/year. Cleanup only. |
| 2026-12-29 | Compressed images in `static/`: resized to at most 2000 px on the long side, JPEG quality 82, kept only when at least 10% smaller. Converted 8 PNGs to JPEG. Kept `gallery/IMG_8774.PNG` at full original size. | `static/` 126.0 MB → 104.9 MB (−17%). `gallery/` 27 MB → 15 MB (−44%). Lowers Amplify data transfer for every visitor. Pushed and deployed in commit `91a219f`. |
| 2026-12-29 | Added `customHttp.yml`: `Cache-Control: public, max-age=31536000` (1 year) on all `.jpg`, `.jpeg`, and `.png` files, in both letter cases. HTML pages are not cached this way. | Repeat visitors reuse images instead of downloading them again. First pushed with `[skip-cd]` at 30 days, then changed to 1 year and deployed in commit `63be681`. Checked live: `cache-control: public, max-age=31536000`. |

## Monthly bill by service (USD)

Values rounded to the cent. Raw values are at the end of this file.

| Month | Amplify | Route 53 | Registrar | Tax | Other | Total |
|---|---|---|---|---|---|---|
| 2025-11 | 0.18 | 1.01 | 26.00 | 0.09 | 0.00 | 27.28 |
| 2025-12 | 0.19 | 1.01 | | 0.09 | 0.00 | 1.29 |
| 2026-01 | 0.19 | 1.01 | | 0.09 | 0.00 | 1.29 |
| 2026-02 | 0.21 | 1.01 | | 0.09 | 0.00 | 1.31 |
| 2026-03 | 0.57 | 1.01 | | 0.12 | 0.00 | 1.70 |
| 2026-04 | 0.39 | 1.01 | | 0.10 | 0.00 | 1.49 |
| 2026-05 | 0.38 | 1.01 | | 0.10 | 0.00 | 1.49 |
| 2026-06 | 0.33 | 1.01 | | 0.10 | 0.00 | 1.44 |
| 2026-07 | 0.32 | 1.01 | | 0.10 | 0.00 | 1.43 |
| 2026-08 | 0.45 | 1.01 | | 0.11 | 0.00 | 1.57 |
| 2026-09 | 0.28 | 1.01 | | 0.10 | 0.00 | 1.40 |
| 2026-10 | 0.38 | 1.01 | | 0.09 | 0.00 | 1.48 |
| 2026-11 | 0.36 | 1.01 | 26.00 | 0.09 | 0.00 | 27.46 |
| 2026-12 (Dec 1 to 29, Cost Explorer) | 0.95 | 1.02 | | 0.13 | 0.00 | 2.09 |

"Other" is Amazon EFS (about $0.0003/month, now deleted), Amazon S3 (about $0.0002/month), and Amazon DynamoDB, CloudWatch, and SNS (all $0.00).

### 12-month totals (2025-12 to 2026-11)

| Service | Total | Share |
|---|---|---|
| Amazon Registrar | $26.00 | 60% |
| Amazon Route 53 | $12.13 | 28% |
| AWS Amplify | $4.06 | 9% |
| Tax | $1.18 | 3% |
| EFS + S3 + DynamoDB + CloudWatch + SNS | under $0.01 | 0% |
| **Total** | **about $43.37** | |

## What each charge is

### Amazon Registrar: $26.00/year

- The yearly renewal of `sigit.cloud`, charged each November. Auto-renew is on, and the domain is paid through 2027-12-12.
- The largest single cost, at 60% of the yearly bill.

### Amazon Route 53: $1.02/month, $0.51/month from January 2027

- A hosted zone costs $0.50/month, plus a cent or two of DNS queries.
- There were two zones:
  - `sigit.cloud` is in use. Its name servers match the domain's name servers.
  - The other, for an old domain, was unused and was **deleted on 2026-12-29**.
- One zone is needed as long as Route 53 serves DNS for `sigit.cloud`.

### AWS Amplify: $0.18 to $0.57/month, $0.95 in December 2026

- Amplify app `sigit.cloud-gatsby` in us-east-1 hosts the site from GitHub `sigitp-git/sigit.cloud-gatsby`.
- It has one branch, `master` (PRODUCTION), with auto-build on and pull-request previews off. Every push to `master` starts a production build.
- The account is billed by usage. It is not on the free Basic plan or the $20 Pro plan.

December 2026 breakdown (Dec 1 to 29):

| Usage type | Quantity | Cost | Rate | Share |
|---|---|---|---|---|
| `USE1-DataTransferOut` (visitors downloading pages and images) | 5.93 GB | $0.889 | $0.15/GB | 94% |
| `USE1-BuildDuration` (builds) | 4.65 min | $0.047 | $0.01/min | 5% |
| `USE1-DataStorage` (hosted files) | 0.43 GB | $0.010 | $0.023/GB | 1% |

Takeaways:
- **Data transfer is what costs money.** Every GB that visitors download costs $0.15. Image-heavy pages (gallery, street photography) drive it.
- **Builds are cheap.** A build costs a few cents at most, so pushing often barely matters. This corrects the 2026-12-08 version of this file, which ranked fewer builds as the second-best saving.

### Tax: $0.09 to $0.13/month

- Follows the size of the bill. It goes down only if the other costs go down.

### Near-zero services

- **Amazon S3, about $0.0002/month:** 11 buckets, all showing zero objects.
  - **Keep them.** Empty buckets cost nothing.
  - Several are named after the domain. If a DNS record ever points at one and it is deleted, someone else could create a bucket with that name and serve content on the subdomain.
  - The small charge may come from old object versions or unfinished uploads, which a plain listing doesn't show. It isn't worth chasing at $0.003/year.
- **DynamoDB, CloudWatch, SNS, $0.00:** within the free tier.
- **EFS:** deleted on 2026-12-29.

## What Amplify pricing looks like now

From https://aws.amazon.com/amplify/pricing/ (read 2026-12-08):

- **Basic, free:** up to 25 apps and 2 backends. When an allowance runs out, that part pauses until next month, and you are never billed for Amplify. On Basic, **content delivery also pauses**, which means the site stops serving until next month.
- **Pro, $20/month and Pro Plus, $45/month:** builds share a CPU and memory pool with server rendering, with no extra charges unless overages are on. Content delivery is flat-rate with no overage charges.
- **Overages (Pro and Pro Plus only):** optional, billed at published rates up to a cap you set.
- **Alerts:** Amplify notifies you at 50%, 80%, and 100% of an allowance.
- AWS Free Tier credits apply to Amplify charges.

Open questions, not checked:
- How many build minutes and how much bandwidth each plan includes.
- Whether this app can move to the new plans, and what happens to its usage-based billing if it does.

At $0.20 to $0.95/month on usage billing, Pro ($20) would cost far more. Basic is free, but the site would go offline if the delivery allowance ran out.

## Site facts that affect cost

Checked in this repo on 2026-12-29, after compression:

- `static/` is **104.9 MB** across 404 files:
  - `gallery/` 15 MB
  - `streetphotography/` 35 MB
  - `streetphotography2/` 32 MB
  - `streetphotography3/` 21 MB
- Files in `static/` are copied to the site **as-is, with no resizing**. Every gallery view downloads the files at their stored size.
- The largest file is `gallery/IMG_8774.PNG` at 3.3 MB, **kept at full size on purpose**. Nothing else is over 0.65 MB.
- About 200 images are 250 to 500 KB. Re-saving them at quality 82 saved under 10%, so they were left unchanged.
- `streetphotography2/newyork2021-leicaq/5.jpe` (0.47 MB) is not used by any page. It costs storage only, about $0.0001/month.
- Blog post images in `src/mdblogs/` go through `gatsby-remark-images`, which serves resized copies (max width 590 px). Large originals there are not sent to readers.
- `amplify.yml` caches `node_modules` between builds.

### Files renamed by the PNG to JPEG conversion

All in `static/gallery/`. References were updated in `src/pages/gallery.js`, and in the 2022 re:Invent blog post for `AWS-reinvent2021-sigit.2`.

| Before | After |
|---|---|
| `AWS-reinvent2021-sigit.1.png` | `AWS-reinvent2021-sigit.1.jpg` |
| `AWS-reinvent2021-sigit.2.png` | `AWS-reinvent2021-sigit.2.jpg` |
| `IMG_0555.HEIC.png` | `IMG_0555.HEIC.jpg` |
| `IMG_0556.HEIC.png` | `IMG_0556.HEIC.jpg` |
| `IMG_0768.PNG` | `IMG_0768-2.jpg` (`IMG_0768.jpg` already existed) |
| `IMG_2869.HEIC.png` | `IMG_2869.HEIC.jpg` |
| `sparring 3tvs1-1.png` | `sparring 3tvs1-1.jpg` |
| `sparring 3tvs1-2.png` | `sparring 3tvs1-2.jpg` |

Any outside link to the old `.png` addresses stops working once this is deployed. Originals are in git history and were also backed up locally to `/tmp/static-backup-20261229`, which is temporary.

## How to lower the costs further

What's left, ordered by savings.

### 1. Push the compressed images (done 2026-12-29)

- Pushed in commit `91a219f`. Compare January 2027 Amplify data transfer with December 2026 (5.93 GB, $0.89) to see the effect.

### 2. Browser caching headers for images (done and checked live 2026-12-29)

- `customHttp.yml` in the repo root sets `Cache-Control: public, max-age=31536000` (1 year) on image files (`**/*.jpg`, `**/*.JPG`, `**/*.jpeg`, `**/*.JPEG`, `**/*.png`, `**/*.PNG`).
- The patterns match image extensions instead of folders, so the gallery and street photography HTML pages still update right away.
- Deployed in commit `63be681`. A live check returned `cache-control: public, max-age=31536000`.
- If headers are also set in the Amplify console, `customHttp.yml` replaces them.
- To check again: `curl -sI https://sigit.cloud/gallery/IMG_8774.PNG | grep -i cache-control` should show `max-age=31536000`. Before the change it showed Amplify's default, `public, max-age=0, s-maxage=31536000` (browsers recheck every visit; only the CDN caches).
- Trade-off: after replacing an image under the same name, returning visitors may see the old one for up to a year. Use a new file name when replacing.

### 3. Compress further, if needed (not done)

- About 200 images are 250 to 500 KB at up to 2000 px.
- Going to 1600 px or quality 75 would roughly halve them, with a visible quality cost on a photography site. Worth it only if data transfer stays high in January and February 2027, after items 1 and 2.

### 4. Look at the domain renewal. Up to $26/year, the biggest line

- $26/year is the Route 53 price for this domain.
- Moving the domain to another registrar could cost less, but compare first-year and renewal prices. A transfer usually adds a year paid up front.
- DNS can stay in Route 53 after a transfer, so the $0.50/month zone cost stays.
- No other registrar's prices were checked.

### 5. Fewer builds. Small effect

- Builds cost about $0.01/minute. Batching pushes and adding `[skip-cd]` to commit messages that don't change the site saves cents, not dollars.

### What can't be lowered

- Tax follows the bill.
- One hosted zone ($6/year) is needed as long as Route 53 serves DNS for the domain.
- The domain renewal is needed every year, at some registrar.

## Guardrails

- **AWS Budget `sigit-cloud-monthly-5usd`** (created 2026-12-29): $5/month cost budget with email alerts at actual 80%, actual 100%, and forecast above 100%.
- **Cost Anomaly Detection** (set up 2026-12-29): monitor `sigit-cloud-services` watches each service. Subscription `sigit-cloud-daily-anomalies` sends a daily email when one service's cost impact is $0.50 or more. Free. It may not flag very small changes while it learns normal spending.
- **Amplify usage alerts:** Amplify emails at 50%, 80%, and 100% of an allowance.
- **Cost Explorer API calls cost $0.01 each.** Use the console for routine checks.

## How to check

Run in CloudShell in the blog account.

```bash
# Hosted zones (should list only sigit.cloud.)
aws route53 list-hosted-zones --query 'HostedZones[].Name' --output text

# Budget and its alerts
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)
aws budgets describe-budgets --account-id "$ACCOUNT_ID" \
  --query 'Budgets[].[BudgetName,BudgetLimit.Amount,CalculatedSpend.ActualSpend.Amount]' --output table

# Cost Anomaly Detection subscription
aws ce get-anomaly-subscriptions --region us-east-1 \
  --query 'AnomalySubscriptions[].[SubscriptionName,Frequency,ThresholdExpression.Dimensions.Values[0]]' --output table

# Amplify cost by usage type, this month ($0.01 per call)
START=$(date +%Y-%m-01); END=$(date -d tomorrow +%F)
aws ce get-cost-and-usage --region us-east-1 --time-period Start=$START,End=$END \
  --granularity MONTHLY --metrics UnblendedCost UsageQuantity \
  --filter '{"Dimensions":{"Key":"SERVICE","Values":["AWS Amplify"]}}' \
  --group-by Type=DIMENSION,Key=USAGE_TYPE \
  --query 'ResultsByTime[0].Groups[].[Keys[0],Metrics.UsageQuantity.Amount,Metrics.UnblendedCost.Amount]' \
  --output table
```

## Raw billing data (USD)

From the billing export. December 2026 is month to date at the time of the export.

| Month | AWS Amplify | DynamoDB | EFS | Registrar | Route 53 | SNS | S3 | CloudWatch | Tax |
|---|---|---|---|---|---|---|---|---|---|
| 2025-11 | 0.1847941147 | 0 | 0.0002986560 | 26.00 | 1.0070588000 | 0 | 0.0002382660 | 0 | 0.09 |
| 2025-12 | 0.1901836999 | 0 | 0.0002987160 | | 1.0071812000 | | 0.0002382660 | 0 | 0.09 |
| 2026-01 | 0.1941333763 | 0 | 0.0002987160 | | 1.0070708000 | | 0.0002382660 | 0 | 0.09 |
| 2026-02 | 0.2122505930 | 0 | 0.0002987040 | | 1.0074164000 | | 0.0002382660 | 0 | 0.09 |
| 2026-03 | 0.5738163695 | 0 | 0.0002987160 | | 1.0079668000 | | 0.0002382660 | 0 | 0.12 |
| 2026-04 | 0.3850775308 | 0 | 0.0002986560 | | 1.0089772000 | | 0.0002382660 | 0 | 0.10 |
| 2026-05 | 0.3768523427 | 0 | 0.0002987160 | | 1.0096916000 | | 0.0002382660 | 0 | 0.10 |
| 2026-06 | 0.3263698858 | 0 | 0.0002986560 | | 1.0105732000 | | 0.0002382660 | 0 | 0.10 |
| 2026-07 | 0.3223350698 | 0 | 0.0002987160 | | 1.0104084000 | | 0.0002382660 | 0 | 0.10 |
| 2026-08 | 0.4523694862 | 0 | 0.0002987160 | | 1.0114568000 | | 0.0002382660 | 0 | 0.11 |
| 2026-09 | 0.2840567037 | 0 | 0.0002986560 | | 1.0119352000 | | 0.0002382660 | 0 | 0.10 |
| 2026-10 | 0.3806950538 | 0 | 0.0002987160 | | 1.0122292000 | | 0.0002382629 | 0 | 0.09 |
| 2026-11 | 0.3591097757 | 0 | 0.0002980800 | 26.00 | 1.0147028000 | 0 | 0.0002382660 | 0 | 0.09 |
| 2026-12 (export, month to date) | 0.9127494467 | 0 | 0.0002698080 | | 1.0149484000 | | 0.0002152052 | 0 | 0.13 |

Cost Explorer, Dec 1 to 29, 2026: Amplify 0.9453260125, EFS 0.000274626, Route 53 1.0152156, S3 0.0001876476 (us-east-1) + 0.0000285418 (ap-southeast-1), Tax 0.13.
