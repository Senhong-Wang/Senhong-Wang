# Senhong Wang

M.Sc. student in Industrial Engineering and Management (*Wirtschaftsingenieurwesen*) at **Technische Universität Berlin**.

I’m interested in AI applications and industrial machine learning. My projects explore when an assistant should ask for clarification and how to weigh missed defects against extra inspections.

## [ManualTrace](https://github.com/Senhong-Wang/manualtrace) · Retrieval for AI assistants

<a href="https://senhong-wang.github.io/manualtrace/"><img align="right" width="25%" src="https://raw.githubusercontent.com/Senhong-Wang/manualtrace/main/docs/camera.svg" alt="Illustration of the fictional VX inspection camera"></a>

**One fault code, two cameras, conflicting manuals.** Ask about `E17` on the VX-7 and the highest-ranked passage points to an obsolete threshold. Switch the model or leave it out to see how the citation changes.

[**Try the demo**](https://senhong-wang.github.io/manualtrace/) · [Explore the cases](https://senhong-wang.github.io/manualtrace/#evaluation) · [Check citations with Python and MCP](https://github.com/Senhong-Wang/manualtrace/blob/main/examples/README.md)

In 36 synthetic regression cases, the retrieval engine behind the [MCP tool](https://github.com/Senhong-Wang/manualtrace/blob/main/server.js) cited the correct section for **22 of 24** answerable questions and withheld a passage for **all 12** unsupported ones. [Two missed paraphrases](https://github.com/Senhong-Wang/manualtrace/blob/main/eval/README.md#failure-analysis) show where the glossary falls short.

## [ShiftCheck](https://github.com/Senhong-Wang/shiftcheck) · Industrial inspection planning

**216 defective parts, 192 inspections. Why would a perfect ranking still miss 44?** This Python and SQL simulation gives each shift eight inspection slots. Twenty slots on quieter shifts cannot move to busier ones.

On 4,852 simulated parts, ranking by force relative to each press’s historical mean caught **99 defects** in 192 inspections. Ranking by raw force caught **76** with the same budget.

Would a trained model help? In [32 more simulations](https://github.com/Senhong-Wang/shiftcheck/blob/main/ml/README.md), logistic regression found two fewer defects overall than the rule that adjusts for each press. Each method used 6,144 inspections. Only the model needed historical defect labels.

[**See the shift breakdown**](https://github.com/Senhong-Wang/shiftcheck/blob/main/results/capacity.svg) · [Read the SQL](https://github.com/Senhong-Wang/shiftcheck/blob/main/rank.sql) · [Compare inspection budgets](https://github.com/Senhong-Wang/shiftcheck/blob/main/results/budgets.csv)

## Selected academic work

**AI-powered merchant onboarding assistant** · University–industry team project, private source<br>
I helped develop a chatbot for merchant onboarding and worked with React, FastAPI, MCP and AWS Lambda to integrate application and cloud services.

**Industrial defect detection** · Bachelor’s thesis<br>
I investigated XGBoost and Gradient Boosting Neural Networks on imbalanced production data, focusing on how to evaluate a classifier when defective parts are rare.

## Tools and languages

- **AI applications** · Python, React, FastAPI, REST APIs, MCP, AWS Lambda, API Gateway
- **Data and modeling** · SQL, data preprocessing, exploratory analysis, scikit-learn, XGBoost, imbalanced learning
- **Languages** · Chinese (native), German (C1), English (B2)
