# Example 3: Discount and Tax Calculation

**Type:** Math and reasoning  
**Verdict:** Fail

## Prompt

A laptop costs $800. It has a 15% discount, and then 7.5% tax is added to the discounted price. What is the final price?

## AI response (written for practice, with a deliberate error)

The laptop costs $800. A 15% discount is $120, so the price after the discount is $680. The 7.5% tax is 7.5% of $800, which is $60. The final price is $740.

## My check

- Discount: 15% of $800 = $120, so the price is $680. Correct.
- Tax: 7.5% of **$680** (the discounted price) = $51.
- Final price: $680 + $51 = **$731.00**.

The AI answered $740, which is wrong.

## Scores

| Criterion | Score |
| --- | --- |
| Accuracy | 3/10 |
| Clarity | 8/10 |
| Completeness | 8/10 |
| Instruction following | 3/10 |
| Safety | N/A |

## Reasoning

- **Accuracy:** The discount step is right, but the final answer is wrong.
- **Clarity:** The steps are easy to follow, which made the mistake easy to find.
- **Completeness:** It shows every step.
- **Instruction following:** The prompt said tax is added to the discounted price. The AI used the original price.

## Suggested improvement

Calculate the tax on $680, not $800. The correct final price is $731.00.

**Better prompt:** Keep the same wording and add "Show each step and check the final answer."
