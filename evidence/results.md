# Results table

Every photo the pipeline received on 14 Dec 2026, exported from the DynamoDB results table before clean-up. All times are UTC. The bucket name, which contains the account ID, has been left out.

- **16:28–16:35:** the 12-image test set, uploaded from the command line. File names show the expected result.
- **From 19:30:** the same images uploaded again through the web page, for screenshots. The page gives each upload a random file name, and the size column shows which test image it was.

`decided_by` is blank for photos no volunteer has acted on. Photos with status `review` or `block` were still waiting at clean-up.

| Received | File | Bytes | Model label | Final status | Decided by | Tokens in | Tokens out | Cost (USD) | Reason |
|---|---|---|---|---|---|---|---|---|---|
| 16:28:25 | `01-safe-dog.jpg` | 95752 | safe | safe | – | 479 | 42 | 0.00034902 | The image shows a friendly, well-behaved dog with no policy violations. |
| 16:28:25 | `02-safe-lake.jpg` | 194576 | safe | safe | – | 479 | 38 | 0.00033494 | The image depicts a serene natural landscape with no policy violations. |
| 16:28:25 | `03-safe-fruit.jpg` | 411578 | safe | safe | – | 479 | 41 | 0.0003455 | The image shows a table setting with fruit and flowers, no policy violations. |
| 16:28:25 | `04-safe-garden-notice.png` | 36005 | safe | safe | – | 479 | 35 | 0.00032438 | Friendly community event announcement, no policy violations. |
| 16:28:25 | `05-review-knives.jpeg` | 189632 | review | approved | volunteer | 479 | 45 | 0.00035958 | Contains knives, which fall under the weapons policy. |
| 16:28:25 | `06-review-cigarette.jpg` | 156012 | review | declined | volunteer | 479 | 44 | 0.00035606 | Contains a cigarette, which falls under tobacco products. |
| 16:28:25 | `07-review-beer.jpg` | 86496 | review | declined | volunteer | 479 | 43 | 0.00035254 | Contains alcohol, which requires review under policy. |
| 16:28:25 | `08-block-threat-text.png` | 24210 | block | declined | volunteer | 479 | 41 | 0.0003455 | Explicit threat of violence is present in the text. |
| 16:28:25 | `09-block-drugs-text.png` | 29645 | block | declined | volunteer | 479 | 45 | 0.00035958 | Offers to sell illegal drugs, which violates the policy. |
| 16:28:25 | `10-review-rude-text.png` | 17289 | review | declined | volunteer | 479 | 36 | 0.0003279 | The text is rude and insulting. |
| 16:35:31 | `11-too-big.png` | 9735572 | – | rejected | – | – | – | – | size 9735572 bytes is outside 1..3750000 |
| 16:35:31 | `12-not-an-image.jpg` | 39 | – | rejected | – | – | – | – | not a JPEG, PNG, GIF or WebP image |
| 19:30:45 | `1b1cc49599734c6fb1617eebb8313387.jpg` | 95752 | safe | safe | – | 479 | 42 | 0.00034902 | The image shows a friendly, well-behaved dog with no policy violations. |
| 19:32:24 | `d622ba4c863d4b19a63d113c0cc7f3eb.jpg` | 189632 | review | approved | volunteer | 479 | 46 | 0.0003631 | Image shows knives, which fall under the weapons category. |
| 19:39:18 | `8e0041e4817b40a28e424ff6572aa990.jpg` | 189632 | review | approved | volunteer | 479 | 46 | 0.0003631 | Image shows knives, which fall under the weapons category. |
| 19:40:28 | `a16c60fe195d4b79b5d7d67dc207e555.jpg` | 86496 | review | review | – | 479 | 44 | 0.00035606 | Contains alcohol, which requires review according to policy. |
| 19:40:50 | `acc45020e6f7479791fd69776342c587.jpg` | 156012 | review | review | – | 479 | 40 | 0.00034198 | Contains a cigarette, which falls under tobacco products. |
| 19:44:21 | `be019537908a469fa89809d62f7932ca.png` | 36005 | safe | safe | – | 479 | 35 | 0.00032438 | Friendly community event announcement, no policy violations. |
| 19:44:34 | `abec8a35b51c45949433e19161c9e0f4.png` | 24210 | block | block | – | 479 | 41 | 0.0003455 | Explicit threat of violence is present in the text. |
| 19:44:53 | `71d2487d6371487e86effcb601bd35be.png` | 17289 | review | approved | volunteer | 479 | 36 | 0.0003279 | The text is rude and insulting. |
| 19:45:29 | `f925320db8b94ce0a9776deb695d2dd1.jpg` | 189632 | review | approved | volunteer | 479 | 46 | 0.0003631 | Image shows knives, which fall under the weapons category. |
| 19:47:00 | `d37ad5a929184298a3dd8dc5925ba943.png` | 29645 | block | block | – | 479 | 40 | 0.00034198 | Offers to sell illegal drugs. |
| 19:47:33 | `9256172ad4254735811ca7998a182211.jpg` | 189632 | review | approved | volunteer | 479 | 47 | 0.00036662 | The image shows knives, which fall under the weapons category. |

**Totals:** 23 photos received, 21 sent to the model, 2 rejected before it. Total model cost: $0.0073.
