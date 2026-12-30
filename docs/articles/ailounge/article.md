<!--
AI Lounge metadata (new take on the banking modernization articles)
Type: Article
Title: One cent off: why AI can propose but shouldn't approve
Spaces (max 4): AI Engineering, Testing and Evals, AI Safety & Alignment
Tags: AI evaluation, Human in the loop, Banking
Cover: banner.jpg (first image, 1600x900); second image: diagrams/propose-verify-approve.png
Live: https://ai.lounge.ai/p/one-cent-off-why-ai-can-propose-but-shouldn-t-approve-dec-30-2026
Published: 2026-12-30
-->

# One cent off: why AI can propose but shouldn't approve

**TL;DR:** A model can write code that looks right, passes review and is still wrong by one cent. Asking a model to check it gives you an opinion. Evidence has to come from something that can't be persuaded, and a person has to sign it.

Here is a calculation a bank might do for every account, every month: balance times yearly rate, divided by 1200. With a balance of 1,000.00 at 5%, the exact result is 4.1666 and so on. An old COBOL program pays 4.16. A clean Java version pays 4.17.

Nobody made an obvious mistake. The COBOL statement doesn't say `ROUNDED`, so it cuts off the extra decimals. The Java version uses banker's rounding, which is a sensible default for money. I'd probably have approved it in a review.

I built this example for a project on modernizing banking systems, but the lesson isn't about COBOL. If your product uses a model for something where a wrong answer costs money, you have a version of this cent somewhere.

## Two lines that both look right

These are the two return lines from the Java class in the repo. The first gives the same result as the old program, the second is the one most reviewers would accept:

```java
return balance.multiply(annualRatePercent).divide(MONTHS_TIMES_PERCENT, MONEY_SCALE, RoundingMode.DOWN);
return balance.multiply(annualRatePercent).divide(MONTHS_TIMES_PERCENT, MONEY_SCALE, RoundingMode.HALF_EVEN);
```

The repo has a small test file with eight accounts, worked out by hand for the example. The second version gets three of them wrong and five right. That's the uncomfortable part. Check two or three accounts by hand and you could easily see only correct ones.

Ask a model to translate the COBOL and you might get either line. Both compile and both look professional.

## A second model is a second opinion

The common next step is to have another model review the first. I do think that helps. It catches missing cases, odd names and plain bugs, and it's cheap.

But look at what it can know here. The reviewer sees one line that truncates and one that rounds, and nothing in the Java says which one the bank has been paying for years. If the reviewer says "looks correct", you've learned that the code is plausible. You already knew that.

So I'd separate two questions that often get mixed. "Is this good code?" is something a model can help with. "Is this the right answer?" needs a source of truth outside the model.

## Give each step to whoever can do it

The split I use in the project fits in one line: AI proposes, deterministic tools verify, people approve. In a bit more detail:

- **Facts come from tools:** a parser or a query lists what calls what and which field goes where. It gives the same answer tomorrow.
- **Interpretation comes from the model:** it explains the rule in plain language, points at the source lines and suggests test inputs, especially the strange ones.
- **Proof comes from a comparison:** run the same inputs through the old system and the new one, and compare to the cent. The expected values never come from the model.
- **Approval comes from a person with a name:** someone confirms that the rule is what the business wants, and it's recorded.

As a flow (the full diagram is at the end of the post):

```text
tools: facts -> AI: proposal -> check against the truth -> person signs -> ship
                   ^                    |                       |
                   +---- mismatch ------+------- rejected ------+
```

![Flow: tools produce facts, AI produces a proposal, a deterministic check compares it with the source of truth, a named person approves, then it ships. A mismatch or a rejection sends the work back to the proposal](diagrams/propose-verify-approve.png)

What I like about this split is that it survives a model upgrade. When a better model comes out, you change the proposal step and leave the checks alone. You don't have to reopen the whole discussion about trust.

## Outside a bank

You need a source of truth, and it depends on what you build. Some examples of what I'd look for:

- **Invoice extraction:** the lines have to add up to the total, and the supplier has to exist in your records.
- **Generated SQL:** run it on a small dataset where you already know the answer.
- **Support answers:** every claim about a refund has to match a policy paragraph, and the refund itself goes through normal code with its own limits.
- **Code migration:** the old system is the reference, for as long as you can still run it.

If you can't name the source of truth for a feature, I think that's the most useful thing you can learn before launch. Then the honest design is a suggestion a person confirms, not an action.

## Where this gets weaker

- **Low stakes:** for a draft email or a brainstorm, a person reading it is enough. All this would be wasted effort.
- **The truth can be wrong:** an old system has bugs too. A comparison tells you the results differ, not which one is right. That's why a person is still at the end.
- **No single answer:** for summaries or tone you can't compare to the cent. Scored examples and a model as judge are reasonable there, as long as people check the judge from time to time.
- **Tired approvers:** if someone has to click "approve" two hundred times a day, you no longer have an approval. Send people the exceptions, not everything.

Eight accounts also prove very little on their own. They show the idea. A real migration needs real volumes, month-end and the strange accounts nobody remembers opening. And I have no numbers from a live project to give you here.

## Try it on one feature

1. Pick one place where your product acts on a model's output.
2. Write down where the right answer comes from, without using the word "model".
3. Turn it into a check that runs every time, with a tolerance you chose on purpose.
4. Put a name next to that tolerance.

Step 4 sounds like paperwork. I'd expect it to start the most useful argument of the four.

## Wrapping up

A cent is small, which is why it's a good test. A model can find the rule, explain it and write the code faster than I can. What it can't do is be the reason you believe the result.

What's the source of truth in what you're building? And is there a step where one model is quietly approving another? Let me know in the comments.

**Examples repository:** the COBOL statement, both Java versions, the eight test accounts and the rule template are in [github.com/wallaceespindola/banking-modernization-with-ai](https://github.com/wallaceespindola/banking-modernization-with-ai).

---

Need more tech insights?

Check out my [GitHub](https://github.com/wallaceespindola/), [LinkedIn](https://www.linkedin.com/in/wallaceespindola/), and [Speaker Deck](https://speakerdeck.com/wallacese).

Happy coding!

Wallace Espindola, Solution Architect
