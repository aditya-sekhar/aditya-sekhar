## Aditya Sekhar

**AI Architect at Comcast — payment fraud, identity, and ML systems that sit in front of money.**

I build systems where a probabilistic component has to live inside a deterministic guarantee. My working thesis: **keep the model off the critical path.** On the fraud platform I lead, models are trained offline and a rule engine decides online — so the business can retune its risk appetite without a retrain or a redeploy, and every decision stays explainable to audit. The same split shows up in everything else I build.

Before fraud, I architected the identity platform handling 10M+ authentications a day across Comcast and its partner operators.

📄 **[Portfolio and flagship work →](https://aditya-sekhar.github.io/portfolio/)**

### What's here

The repos below are deliberately from-scratch — the mechanism written out in plain code, no framework hiding it. They're the teaching half of my work; the production half lives behind Comcast's walls and is written up on the portfolio site instead.

- **[LogisticRegression](https://github.com/aditya-sekhar/LogisticRegression)** — logistic regression with no libraries. The classifier every fraud system starts from, and the place where you learn that the threshold is a business decision, not a model output.
- **[LinearRegression](https://github.com/aditya-sekhar/LinearRegression)** — gradient descent by hand, no packages.
- **[MLPhases](https://github.com/aditya-sekhar/MLPhases)** — the three phases of an ML project, end to end.
- **[LocalLLM](https://github.com/aditya-sekhar/LocalLLM)** — running LLMs locally with Hugging Face Transformers.
- **[AIChatBot-Reflection](https://github.com/aditya-sekhar/AIChatBot-Reflection)** — self-reflection and iterative improvement in an LLM loop.

### Elsewhere

- **[LinkedIn](https://www.linkedin.com/in/adityasekhar)** — writing on production LLM architecture, and on moving from Senior Manager back to IC.
- **[YouTube — AnyBodyCanML](https://www.youtube.com/@AnyBodyCanML)** — ML fundamentals, explained.
