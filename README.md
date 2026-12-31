# LevelUp Air support assistant: launch memo

Week 1 assignment of the AI System Design Bootcamp by LevelUp Labs. A storm grounded half the fleet, 4,000 cancellation emails piled up, and I tested whether an open-weight model can draft the replies.

**Models:** Qwen/Qwen3-1.7B and Qwen/Qwen3-4B, run on a Colab T4 GPU.

## My call

**Decision:** Go, with conditions

**Why:** Larger, thinking off achieved 5 out of 5 correct answers while staying within the manager's limits of 8 seconds per reply and $100 for 4,000 emails. It provides the best balance of accuracy, speed, and cost, so it is the best option for launch.

**Launch settings:** Use the Larger model with thinking off. Include clear system instructions covering cancellation and refund policies, calculating 120% travel credit, adding multiple ticket fares before calculating credit, language requirements, and escalation rules. Keep only the relevant recent conversation history to maintain context and reduce token costs.

**What still needs a person:** A person should handle complicated refund disputes, unclear cancellation policies, missing flight information, unusual payment situations, customer complaints, and cases where the assistant is uncertain. A person should also monitor response accuracy and review escalated cases.

## What I found

### My prompt against my manager's

I judged each reply to the 10 test emails against its correct answer.

| Prompt | Emails right | Tokens |
|---|---|---|
| My manager's | 10 of 10 | 71 |
| My best (1 try) | 8 of 10 | 83 |

My prompt got **2 fewer emails right** than my manager's.

My prompt:

```
You are the support assistant for LevelUp Air.
If we cancel your flight, you can choose a full refund to your original payment method, or travel credit worth 120% of the fare.
If your flight is delayed, we don't offer refunds or credit, and you can rebook for free.
Must be clear on flight name
must mention the choice
Reply in 3 sentences or fewer.
```

### Challenge 1: language expansion

| Language | Emails | Mean input | Mean output | Cost per 1,000 |
|---|---|---|---|---|
| English | 10 | 108.1 | 26.0 | $2.381 |
| Spanish | 5 | 112.2 | 28.4 | $2.542 |
| Hindi | 5 | 160.0 | 115.0 | $7.350 |

Assumed prices per million tokens are $10 input and $50 output, without prompt caching. I used 10 English emails for the baseline and 5 matched cases for each new language.

**Language rule:** reply in {language}

**What changed:** Nothing fails here

With the challenge 1 prompt, English alone costs $2,381.00 per month. Full expansion costs $4,854.00. My plan adds 70,000 Spanish and 190,000 Hindi emails for a total of $3,955.44 per month. Extra funding needed above $3,000 is $955.44.

### Challenge 2: when to ask a human

**Escalation rule:** don't refund for un mentioned flight emails

The expansion estimate predates this rule. Rerun the estimate with the final prompt before committing to a budget.

### Challenge 3: long chats stay on track

| Run | Policy at message 8 | Reply to message 8, as I judged it | Tokens sent |
|---|---|---|---|
| 32,768 tokens, the real window, the code now | in | right | 465 |
| 300 tokens, a pretend window, the code now | cut | right | 282 |
| 300 tokens, a pretend window, your fixed code | in | not judged | 299 |

### Challenge 4: refund amounts are right

| Setup | Amounts right, as I judged them | Seconds per reply | Thinking tokens per email | Cost for 4,000 emails |
|---|---|---|---|---|
| Small, thinking off | 5 of 5 | 1.5 | 0 | $12.27 |
| Small, thinking on | 5 of 5 | 22.6 | 451 | $106 |
| Larger, thinking on | 5 of 5 | 28.7 | 416 | $308 |
| Larger, thinking off | 5 of 5 | 3.8 | 0 | $58.06 |

Within my manager's limits (each reply within 8 seconds, $100 for all 4,000 emails), I'd launch with **Small, thinking off**, the most accurate setup within both.

Cost for 4,000 emails is a projection from the test emails, at pretend per-token prices.

## My experiments

- **My context-trimming function:** 3 of 3 checks passed.

## My answers along the way

**Prototype: my prompt against my manager's**

- What my manager's prompt got wrong: job cancel
- What I added to fix it: make sur to mention the details correctly. 

**Challenge 1: language expansion**

- My recommendation and evidence: choose by keywords

**Challenge 2: when to ask a human**

- What changed: I didn't like to inspecct it.

**Challenge 3: long chats stay on track**

- What happened at message 8: The reply to message 8 went wrong because the model dropped the policy when the conversation history became too long. Without the policy, the model could not follow the original instructions correctly.
- What I would do about it: I would never let important customer information, such as their fare, booking details, or travel requirements, disappear. I would keep these details in a separate summary or pinned memory and always include them when sending conversation history to the model.

**Challenge 4: refund amounts are right**

- What the small model got wrong: The small model got the credit amounts wrong by not consistently calculating 120% of the total fare correctly, especially when multiple tickets were involved. It needed to add all fares first and then multiply by 1.2.
- Whether my pick changes with a looser time limit: Yes, my pick would change to Larger, thinking on, because it got all 5 replies right and would meet the 30-second limit. This shows that choosing a model depends on the manager's priorities and constraints. A more accurate model may be worth the extra time and cost, but only if it stays within the allowed budget.

