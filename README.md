# Senhong Wang

M.Sc. student in Industrial Engineering and Management (*Wirtschaftsingenieurwesen*) at **Technische Universität Berlin**.

I’m interested in AI applications and industrial machine learning. My projects explore when an assistant should ask for clarification and how to weigh missed defects against extra inspections.

## [ManualTrace](https://github.com/Senhong-Wang/manualtrace) · Retrieval for AI assistants

<a href="https://senhong-wang.github.io/manualtrace/"><img align="right" width="25%" src="https://raw.githubusercontent.com/Senhong-Wang/manualtrace/main/docs/camera.svg" alt="Illustration of the fictional VX inspection camera"></a>

**One fault code, two cameras, conflicting manuals.** The top result for `E17` on the VX-7 gives an obsolete threshold of 12 ms. The current manual says 8 ms. Try asking [why the alarm appears](https://senhong-wang.github.io/manualtrace/#lookup/e17-cause) and [how long it lasts](https://senhong-wang.github.io/manualtrace/#lookup/e17-duration). The manual answers only the first question.

[**Try the demo**](https://senhong-wang.github.io/manualtrace/) · [Explore the cases](https://senhong-wang.github.io/manualtrace/#evaluation) · [Check citations with Python and MCP](https://github.com/Senhong-Wang/manualtrace/blob/main/examples/README.md)

In 36 synthetic regression cases, the [MCP tool](https://github.com/Senhong-Wang/manualtrace/blob/main/server.js) cited the correct section for **22 of 24** answerable questions and withheld a passage for **all 12** unsupported ones. A [three-language follow-up](https://github.com/Senhong-Wang/manualtrace/blob/main/eval/intent/README.md) traces four wrong citations to discarded question words and shows why valid paraphrases still go unanswered.

## [ShiftCheck](https://github.com/Senhong-Wang/shiftcheck) · Industrial inspection planning

<a href="https://senhong-wang.github.io/shiftcheck/"><img align="right" width="27%" src="https://raw.githubusercontent.com/Senhong-Wang/shiftcheck/main/docs/presses.svg" alt="Two presses on the simulated assembly line"></a>

**216 defective parts, 192 inspections. Why would a perfect ranking still miss 44?** This Python and SQL simulation gives each shift eight inspection slots. Twenty slots on quieter shifts cannot move to busier ones.

[**Try the inspection planner**](https://senhong-wang.github.io/shiftcheck/) · [See the shift breakdown](https://github.com/Senhong-Wang/shiftcheck/blob/main/results/capacity.svg) · [Read the SQL](https://github.com/Senhong-Wang/shiftcheck/blob/main/rank.sql)

On 4,852 simulated parts, adjusting for each press’s historical mean caught **99 defects**, compared with **76** using raw force. [Raising the limit to 12](https://senhong-wang.github.io/shiftcheck/?slots=12) caught 18 more defects at the cost of 96 extra checks.

Would a trained model help? In [32 more simulations](https://github.com/Senhong-Wang/shiftcheck/blob/main/ml/README.md) at eight inspections per shift, logistic regression found two fewer defects overall than the adjusted rule. Each method used 6,144 inspections. Only the model needed historical defect labels.

## Selected academic work

**AI-powered merchant onboarding assistant** · University–industry team project, private source<br>
I helped develop a chatbot for merchant onboarding and worked with React, FastAPI, MCP and AWS Lambda to integrate application and cloud services.

**Industrial defect detection** · Bachelor’s thesis<br>
I investigated XGBoost and Gradient Boosting Neural Networks on imbalanced production data, focusing on how to evaluate a classifier when defective parts are rare.

## Tools and languages

- **AI applications** · Python, React, FastAPI, REST APIs, MCP, AWS Lambda, API Gateway
- **Data and modeling** · SQL, data preprocessing, exploratory analysis, scikit-learn, XGBoost, imbalanced learning
- **Languages** · Chinese (native), German (C1), English (B2)
