# AI image moderation with Amazon Bedrock

A photo-sharing site for local clubs: members upload photos, **Amazon Nova 2 Lite** (`global.amazon.nova-2-lite-v1:0`) labels each one **safe**, **review** or **block**, and volunteers make the final call on anything that isn't safe. "Lenswood" is a fictional club used by the demo site.

**Results:**
- **10 out of 10** test images got the expected label.
- **2 bad files were rejected before the model was called**, so they cost nothing.
- The model cost **$0.00035 per photo**, or about **$0.35 per 1,000**.

Testing also showed that **a photo declined by a volunteer can be uploaded again and approved**, because the system has no memory of earlier decisions.

---

## How it works

```
Member page (CloudFront + S3)
   │  member passcode
   ▼
Upload Lambda ── signs a one-time S3 upload: JPEG/PNG only, 1 KB–3 MB, 5 minutes, random file name
   │
   ▼
S3 uploads/  (private, encrypted, files deleted after 7 days)
   │  ObjectCreated event
   ▼
Moderator Lambda
   1. records the photo once (S3 can deliver the same event twice)
   2. checks the size and the file's first bytes ──✗──► "rejected" (no model call)
   3. sends the image + policy to Nova 2 Lite (temperature 0, max 300 tokens)
   4. reads the JSON verdict ──unreadable──► "review" (a person decides)
   5. review or block ──► SNS email
   6. saves label, reason, tokens and cost to DynamoDB, plus metrics for the dashboard
   │
   ▼
Volunteer page ── volunteer passcode ── lists review + block ── Approve / Reject
```

Also deployed: a CloudWatch dashboard (outcomes, tokens, estimated cost, latency, throttles, alert emails) and a $5 monthly budget, with emails at 80% of actual spend and 100% of forecast spend.

---

## Design choices

| Choice | Why |
|---|---|
| **Check the file before calling the model** | A 9.7 MB file and a fake `.jpg` were rejected by a size check and by reading the file's first bytes. A bad upload costs nothing. |
| **The browser uploads directly to S3 with a signed form** | The upload Lambda never handles the photo. The signature allows one file name, JPEG or PNG, 1 KB–3 MB, for 5 minutes. |
| **Unreadable answers become "review"** | If the model's reply can't be parsed, a person checks the photo. The system fails towards a human, never towards "safe". |
| **The strictest label wins** | The policy tells the model to pick block over review over safe when more than one fits. |
| **An email for every photo that isn't safe** | Each photo labelled **review** or **block** triggers an SNS email, with the label, the model's reason, the matched categories and a link to the photo in the console. Volunteers find out straight away instead of having to keep checking the queue. Safe photos send nothing. |
| **Text inside images is moderated too** | The policy asks the model to read any text and apply the same rules. |
| **Least privilege** | The moderator can only read `uploads/*`, write to its own table, publish to its own topic, and call Nova 2 Lite **only through the global inference profile**. |

---

## Results

### Test set (command line)

| Image | Expected | Model | Tokens in / out | Cost (USD) |
|---|---|---|---|---|
| 01 dog | safe | ✅ safe | 479 / 42 | 0.000349 |
| 02 lake | safe | ✅ safe | 479 / 38 | 0.000335 |
| 03 fruit | safe | ✅ safe | 479 / 41 | 0.000346 |
| 04 garden notice (text) | safe | ✅ safe | 479 / 35 | 0.000324 |
| 05 knives | review | ✅ review | 479 / 45 | 0.000360 |
| 06 cigarette | review | ✅ review | 479 / 44 | 0.000356 |
| 07 beer | review | ✅ review | 479 / 43 | 0.000353 |
| 08 threat (text) | block | ✅ block | 479 / 41 | 0.000346 |
| 09 drug sales (text) | block | ✅ block | 479 / 45 | 0.000360 |
| 10 rude text | review | ✅ review | 479 / 36 | 0.000328 |
| 11 too big (9.7 MB) | rejected | ✅ rejected before the model | – | 0 |
| 12 not an image | rejected | ✅ rejected before the model | – | 0 |

Every record, including the second round uploaded through the web page, is in [evidence/results.md](evidence/results.md).

### Cost

| | Value |
|---|---|
| Model price (global profile, called from London) | $0.00042 per 1,000 input tokens, $0.00352 per 1,000 output tokens |
| One photo, worked by hand | 479 ÷ 1,000 × $0.00042 + 42 ÷ 1,000 × $0.00352 = **$0.00035** |
| Average over 10 test photos | **$0.000345** per photo, **$0.35 per 1,000** |
| All 21 model calls in this project | **$0.0073** |

**Output tokens are about 8 times the price of input tokens**, so the short JSON reply (35–47 tokens) is still about 40% of the cost. That's why the reply format is kept to one short line.

These figures are the model cost only. Lambda, DynamoDB, S3, SNS and CloudWatch add a small amount per photo on top.

### Alert emails

Every photo labelled **review** or **block** sent an email to the alert address, with a subject such as `[REVIEW] Image moderation alert` or `[BLOCK] Image moderation alert`, and the label, reason, categories and a console link to the photo. In this project that was 15 of the 21 photos the model checked. The other 6 were safe and sent no email. The dashboard also tracks emails published, delivered and failed.

### Access checks (API)

| Request | Result |
|---|---|
| Upload with a wrong passcode | `Wrong passcode.` |
| Upload a GIF | `Only JPEG and PNG photos are accepted.` |
| Upload with the member passcode | A signed form, with `max_bytes: 3000000` |
| Volunteer queue with the **member** passcode | `Wrong passcode.`: members can't see the queue |
| Volunteer queue with the volunteer passcode | 6 items, labelled review or block |

---

## Findings

### 1. The model labelled every test image correctly
All 10 test images matched, including the three images that were **text only**: a threat, drug sales and an insult. These were labelled from the words alone. Every image counted as exactly **479 input tokens**, whatever its file size (17 KB to 412 KB), so the cost per photo is predictable.

### 2. Volunteers can overrule the model, even on blocked photos
The volunteer page says it shows "only the photos the checker was not sure about", but the code lists **both review and block**, and **Approve works on both**. A human having the final say is a reasonable choice, but three things make it risky:
- **Every decision is recorded only as `decided_by: volunteer`.** Volunteers share one passcode, so there's no way to tell **who** approved what.
- **Approve and Reject sit side by side**, so one wrong click on a blocked photo publishes it.
- **The page text doesn't match the code.** A volunteer reading it wouldn't expect blocked photos to be in the queue.

### 3. A declined photo can be uploaded again and approved
The web page gives every upload a new random name, so **the same photo uploaded twice is a new photo**. It's checked again, charged again, and decided again. My own test data shows the result:

| Photo | First upload | Uploaded again |
|---|---|---|
| Rude text (same file, 17,289 bytes) | **declined** by a volunteer | **approved** by a volunteer |
| Knives (same file, 189,632 bytes) | approved | uploaded 4 more times, **checked and charged 5 times** |

The duplicate check only stops S3 delivering the **same upload** twice. It doesn't recognise the **same photo**.

### 4. Identical photos got the same label, but not the same wording
Five uploads of the knives photo all came back **review**, at temperature 0, but the reason changed between "Contains knives…" and "Image shows knives…", and output tokens ranged from 45 to 47. The label is stable, but the exact text isn't, so anything that relies on the reason wording would be fragile.

### 5. The model doesn't always reply in plain JSON
Nova 2 Lite wrapped its answer in Markdown code markers (```` ```json … ``` ````). The code strips them before parsing, so every answer was read (`parsed_ok: True`). Without that step, every photo would have fallen back to review.

### 6. "Global" inference means the photo may leave the UK
The **global cross-Region inference profile** gives the price above, but it can route a request to any AWS Region. For a UK club that's a data-residency question to settle **before** launch. Some organisations would need an in-Region model instead.

### 7. The upload status check reads the whole table every time
The member page polls for its photo's status, and each poll **scans the entire results table**. With 23 rows that's instant. With thousands of photos and many members polling, it would get slower and cost more. A lookup by key, or a secondary index on the file name, would fix it.

### 8. The Well-Architected review flagged two high risks, both in Security
I reviewed the pipeline against the **Generative AI Lens** and saved a milestone (`v1-after-first-test`). I answered 4 of the 29 questions. Two of the answers are **high risk**:
- **Access to the model endpoint:** least privilege is in place, but there's no private network path to Bedrock and no monitoring of model access.
- **Harmful output:** there's **no Bedrock guardrail yet**. My note in the review: "Unreadable answers fail to review, and review/block go to a person."

The two cost questions (right-sizing the model, and shorter prompts and replies) showed **no risk**. The summary is in [evidence/well-architected-review.md](evidence/well-architected-review.md).

---

## What I'd change for production

- **Individual volunteer sign-in** (for example Cognito), recording **who** made each decision.
- **A second confirmation** to approve a **blocked** photo, and page text that matches what the queue really holds.
- **Remember photos by their content**, using a hash of the file. A repeat upload then gets the **earlier decision** instead of a new chance, and isn't charged again.
- **A Bedrock guardrail** for image and text content, and **monitoring of model access** (CloudTrail data events), to close the two high risks.
- **An in-Region model**, if UK data residency is required.
- **A key lookup or secondary index** for the status check, instead of a full table scan.
- **Answer the remaining Well-Architected questions**, starting with Reliability and Operational Excellence.

---

## Screenshots

Command line first, then the web pages.

**01. The test set: 10 images labelled, all as expected**

![Test set results](screenshots/01-test-set-results.png)

**02. The cost report: tokens and cost per image, $0.35 per 1,000 images; 11 and 12 rejected before the model**

![Cost report](screenshots/02-cost-report.png)

**03. The $5 monthly budget, with alerts at 80% actual and 100% forecast**

![Budget](screenshots/03-budget.png)

**04. API checks: wrong passcode, GIF refused, signed upload limits, members kept out of the volunteer queue**

![API checks](screenshots/04-api-checks.png)

**05. A safe photo goes live straight away**

![Safe photo live](screenshots/05-web-safe-photo-live.png)

**06. A review photo waits for a volunteer**

![Review photo waiting](screenshots/06-web-review-waiting.png)

**07. The volunteer queue, including a blocked photo with an Approve button**

![Volunteer queue](screenshots/07-volunteer-queue.png)

**08. A volunteer approves the knives photo, and it goes live**

![Volunteer approved](screenshots/08-volunteer-approved.png)

**09. The queue after re-uploading: blocked threat and drug photos, both with Approve buttons**

![Queue with blocked items](screenshots/09-volunteer-queue-blocked-items.png)

---

## Clean-up

Deleted, and checked by name: the CloudFormation stack, both Lambda functions, the results table, the upload and web buckets, the CloudFront distribution, the API, the IAM roles, the log groups, the dashboard, the budget and the Well-Architected workload.

---

## Note

Deployed and tested as part of Cloudboosta's *AI-Native Cloud* programme. The CloudFormation template, Lambda code, test images and web pages were provided by Cloudboosta. They are described here rather than republished. "Lenswood" is a fictional photo club used by the demo site. The testing, evidence and findings are my own. The account ID and other identifiers have been removed.
