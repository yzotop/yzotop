# Alex Davydov

**Applied AI Engineer · Analytics Systems**

I build tools that check AI-generated claims against source data. My background is in product analytics, experimentation and pricing on two-sided platforms.

[Engineering portfolio](https://davydov.my/engineering/) · [Browser source](https://github.com/yzotop/alexdavydov.github.io/tree/main/engineering) · [LinkedIn](https://www.linkedin.com/in/alexanderdavydow/)

## Can you trust the number?

[Trusted Metrics Copilot · compare the two calculations](https://davydov.my/engineering/trusted-metrics/#definitions)

Two reports cover the same 3,019 orders. One gives an average order value of 342.28. The other gives 341.78. Both calculations are right. Only one deducts returns.

In this synthetic example, you can inspect the two definitions. In a separate [scripted replay](https://davydov.my/engineering/trusted-metrics/#receipt), change the sales figure and see why a well-formed answer fails verification.

### Two more failure cases

- [Metric Knowledge MCP](https://davydov.my/engineering/metric-knowledge/) — compare four ways to retrieve a definition and see how an exact quote can answer the wrong question.
- [SourceWatch](https://davydov.my/engineering/sourcewatch/) — reorder two deliveries and find a safe point to restart the pipeline.

## Would you ship it?

[AB Factory](https://github.com/yzotop/ab-factory-demo) tests rollout decisions on synthetic A/B experiments. A simple rule matched the reference policy on all 100 training cases. On a larger set, it matched 281 of 660 decisions. I looked more closely at the 361 cases where the rule recommended shipping.

| Reference decision on the 361 proposed launches | Cases |
| --- | ---: |
| Ship | 10 |
| Investigate | 260 |
| Do not ship | 91 |

These results describe one deterministic rule on a synthetic dataset. In [one of the 91 rejected launches](https://github.com/yzotop/ab-factory-demo/tree/main/40_ab_factory/vk-style/cases_mvp_v2/case_025), revenue rose 4.71%. Was a seven-day test long enough to rule out a novelty effect?

[Inspect the evaluation code](https://github.com/yzotop/ab-factory-demo/blob/c7c88599b37a592a739e3d14236f94daf14b9310/42_workflows/ab_factory/selfcheck.py) · [Try the trainer](https://yzotop.github.io/ab-factory-demo/trainer.html)

## When data arrives late

Store 16 had the largest increase in the value of returns. The team reviewed it. Then 15 late records moved store 17 into first place. Which parts of the original review still hold?

[Take the 90-second tour in Russian](https://davydov.my/office/#tour) · [Inspect the browser code](https://github.com/yzotop/alexdavydov.github.io/tree/main/office)

This interactive scenario uses synthetic retail data and rule-based behavior in the browser.

[More projects, writing and contact details](https://davydov.my/)
