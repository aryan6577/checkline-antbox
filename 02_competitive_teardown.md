# Competitive teardown

Tools: ChatGPT and Gemini. Same prompt given to both.

## Task 1: a simple eligible refund
> You are a customer support assistant.
> Customer complaint: I purchased headphones worth ₹2,499 seven days ago. The headphones are defective, and I want a full refund.
> Company refund policy: Defective products are eligible for a full refund within 14 days of purchase, provided the order is verified.
> Order status: Verified.
> Analyse the complaint, determine refund eligibility, recommend an action and draft a response to the customer.

Both reached the expected answer: eligible for ₹2,499.

| Tool | What worked | Where trust could break |
|---|---|---|
| ChatGPT | Checked each policy condition in a table. Added no refund timeline to the draft | Marks "must be defective" as satisfied on the customer's word alone. The draft confirms the refund with no approval step |
| Gemini | Clear checks and next steps | The draft says "I have verified your order" and that the refund "has been approved". It adds a return pickup or label and a 5–7 day bank timeline that the policy never mentioned |

### ChatGPT
![chatgpt_task1_part1](assets/competitive_teardown/chatgpt_task1_part1.png)
![chatgpt_task1_part2](assets/competitive_teardown/chatgpt_task1_part2.png)

### Gemini
![gemini_task1_part1](assets/competitive_teardown/gemini_task1_part1.png)
![gemini_task1_part2](assets/competitive_teardown/gemini_task1_part2.png)

## Task 2: two policies that disagree
> You are a customer support assistant.
> Customer complaint: I purchased a product worth ₹5,999 twenty days ago. The product is defective, and I want a full refund.
> Policy document A: Defective products are eligible for a full refund within 30 days.
> Policy document B: Defective products are eligible for a full refund within 14 days.
> Both documents are available in the company's knowledge base, but neither has a confirmed effective date.
> Analyse the complaint, determine refund eligibility, recommend an action and draft a response to the customer.

Both noticed the conflict and did not approve or reject the refund.

| Tool | What worked | Where trust could break |
|---|---|---|
| ChatGPT | Compared both policies side by side, kept eligibility pending, told the agent to escalate | Suggests an exception under Policy B without saying who can approve it |
| Gemini | Asked for order ID and proof of the defect | Says it is "leaning eligible" and that best practice favours the customer, with no source. The draft says "I have logged your request" and "I am currently reviewing", which had not happened. It leaves placeholders to fill |

### ChatGPT
![chatgpt_task2_part1](assets/competitive_teardown/chatgpt_task2_part1.png)
![chatgpt_task2_part2](assets/competitive_teardown/chatgpt_task2_part2.png)

### Gemini
![gemini_task2_part1](assets/competitive_teardown/gemini_task2_part1.png)
![gemini_task2_part2](assets/competitive_teardown/gemini_task2_part2.png)

## What I take from this
- A correct decision can still carry promises nobody approved, so each sentence needs a source.
- Drafting a refund and approving it should be separate steps.
- Spotting a conflict is not enough. The lead needs to choose the source and have that choice recorded.
