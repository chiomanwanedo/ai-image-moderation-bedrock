# Well-Architected review

| | |
|---|---|
| **Workload** | `imgmod-pipeline`: image moderation from S3 to Lambda to Bedrock Nova 2 Lite to SNS and DynamoDB |
| **Lens** | Generative AI Lens (17 Apr 2025) |
| **Milestone** | `v1-after-first-test`, saved 14 Dec 2026 |
| **Environment** | Pre-production, Europe (London) |
| **Questions answered** | 4 of 29 |
| **Risks found** | **2 high**, 0 medium |

The full PDF report isn't published, because it includes the account ID. This is a summary of the answers.

## Answered questions

| Pillar | Question | Answer | Risk |
|---|---|---|---|
| Cost Optimization | How do you select the appropriate model to optimize costs? | Right-size model selection to optimize inference costs | None |
| Cost Optimization | How do you engineer prompts to optimize cost? | Reduce prompt token length; control model response length | None |
| Security | How do you manage access to generative AI endpoints? | Grant least privilege access to foundation model endpoints | **High** |
| Security | How do you prevent generative AI applications from generating harmful, biased, or factually incorrect responses? | None of these. *Note: "No guardrail yet. Unreadable answers fail to review, and review/block go to a person."* | **High** |

## Improvement plan for the two high risks

**Access to generative AI endpoints.** Least privilege is in place. Still missing:
- private network communication between the application and the model
- least-privilege access for the model to any data stores
- monitoring of access to generative AI services and models

**Harmful or incorrect responses.** Still missing:
- guardrails to reduce harmful or incorrect model responses

## Why the answers are what they are

- **Right-sized model:** Nova 2 Lite is a small, low-cost model, and labelling an image into one of three categories doesn't need a larger one.
- **Short prompts and replies:** the policy is one short prompt, and the reply is limited to one JSON line of at most 25 words, with `maxTokens` set to 300. Output tokens cost about 8 times as much as input tokens.
- **The guardrail gap is real:** no Bedrock guardrail is attached. The current safety net is the design: an unreadable answer becomes review, and anything not safe goes to a person.
