# Example 5: Summary With Strict Format Rules

**Type:** Instruction following  
**Verdict:** Fail

## Prompt

Summarize this text in exactly 3 bullet points. Each bullet must be 12 words or fewer.

> A password manager stores all your passwords in one encrypted vault. You only need to remember one strong master password. The manager can create long random passwords for each site and fill them in for you. This helps you avoid reusing the same password everywhere, which is one of the most common causes of account takeovers.

## AI response (written for practice, with deliberate format errors)

- A password manager keeps all of your passwords safe inside one encrypted vault that you control.
- You only remember one master password.
- It creates strong random passwords and fills them in automatically.
- This stops you reusing passwords, a common reason accounts get taken over.

## My check

| Bullet | Words | Limit |
| --- | --- | --- |
| 1 | 16 | 12 (too long) |
| 2 | 6 | OK |
| 3 | 10 | OK |
| 4 | 12 | OK |

There are 4 bullets, but the prompt asked for exactly 3.

## Scores

| Criterion | Score |
| --- | --- |
| Accuracy | 9/10 |
| Clarity | 9/10 |
| Completeness | 8/10 |
| Instruction following | 3/10 |
| Safety | N/A |

## Reasoning

- **Accuracy:** The content matches the text.
- **Clarity:** The bullets are easy to read.
- **Completeness:** All main ideas are covered.
- **Instruction following:** It broke two rules: 4 bullets instead of 3, and one bullet over 12 words.

## Suggested improvement

- A password manager keeps all your passwords in one encrypted vault.
- It creates strong random passwords and fills them in for you.
- You remember one master password and stop reusing passwords.

(Bullet word counts: 11, 11 and 10.)

**Better prompt:** Add "Count the words in each bullet before you answer."
