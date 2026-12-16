# Alex Davydov

**Applied AI Engineer · Analytics Systems**

I build tools that check AI-generated claims against source data. My background is in product analytics, experimentation and pricing on two-sided platforms.

## Can you trust the number?

[Try the portfolio](https://davydov.my/engineering/) · [Compare the two calculations](https://davydov.my/engineering/trusted-metrics/#definitions)

Two reports cover the same 3,019 orders. One gives an average order value of 342.28. The other gives 341.78. Both calculations are right. Only one deducts returns.

In this synthetic example, you can inspect the two definitions. In a separate [scripted replay](https://davydov.my/engineering/trusted-metrics/#receipt), change the sales figure and see why a well-formed answer fails verification.

## Would you ship it?

[AB Factory](https://github.com/yzotop/ab-factory-demo) tests rollout decisions on synthetic A/B experiments. A simple rule matched the reference policy on all 100 training cases. On a larger set, it matched 281 of 660 decisions. I looked more closely at the 361 cases where the rule recommended shipping.

| Reference decision on the 361 proposed launches | Cases |
| --- | ---: |
| Ship | 10 |
| Investigate | 260 |
| Do not ship | 91 |

These results describe one deterministic rule on a synthetic dataset. Which checks would catch the 91 rejected launches before they reached users?

[Inspect the evaluation code](https://github.com/yzotop/ab-factory-demo/blob/c7c88599b37a592a739e3d14236f94daf14b9310/42_workflows/ab_factory/selfcheck.py) · [Try the trainer](https://yzotop.github.io/ab-factory-demo/trainer.html)

## When data arrives late

Store 16 had the largest increase in the value of returns. The team reviewed it. Then 15 late records moved store 17 into first place. Which parts of the original review still hold?

[Take the 90-second tour in Russian](https://davydov.my/office/#tour) · [Inspect the browser code](https://github.com/yzotop/alexdavydov.github.io/tree/main/office)

This interactive scenario uses synthetic retail data and rule-based behavior in the browser.

[More projects, writing and contact details](https://davydov.my/)
