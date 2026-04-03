# Weekly Notes

## What Comes After Agentic AI?

- The next phase of AI evolution isn't about automation — it's about intelligence that can adapt, evolve, collaborate, and govern itself responsibly
- Agentic AI still operates within human-defined boundaries
- The next leap is autonomous intelligence
- We can expect to see a reshaping of IT outsourcing and consulting services as a result

### Autonomous Intelligence

- Adapts goals dynamically based on context
- Learns continuously across domains
- Optimizes itself without explicit retraining
- Balances short-term execution with long-term objectives

At its core, autonomous AI will adapt to different contexts and conditions. It goes beyond following a plan — it writes the plan itself.

- Agentic AI can learn, but only because humans allow it to
- Software companies will shift from AI add-ons to fully AI-native systems

---

## Utilizing Multi-Agent AI Frameworks
How can these be applied in our environment? The idea is multiple AI models working together, each with a distinct purpose.

### Types of Agents

- **Code Analysis and Review**
  - Handles syntax errors, refactoring, and code quality; scans repos to identify redundant code, suggests best practices, and analyzes historical patterns

- **Automated Testing**
  - Generates test cases, runs tests, and catches issues before release to ensure maximum coverage

- **Deployment and Rollback**
  - Monitors real-time user traffic, assesses deployment risks, and manages software releases
  - Automatically initiates rollback procedures if performance drops beyond set thresholds

- **Security and Compliance**
  - Enforces access control policies as needed and helps meet industry-specific regulations

- **Incident Detection and Resolution**
  - Uses predictive analytics to identify patterns that lead to failures and recommends specific remediation actions

- **AI-Powered Observability Agents**
  - Leverages machine learning to detect anomalies in system performance
  - Flags issues before they escalate into major outages
  - Improves system stability by dynamically adjusting resource allocation in response to detected anomalies

---
# AI In the News
## Anthropic - Source Code Leak

- On Tuesday, March 31, Anthropic released version 2.1.88 of its Claude Code package and accidentally bundled a source map file that exposed nearly 2,000 source code files
- That source map pointed to a publicly accessible zip file stored in their R2 bucket
- Anthropic requested GitHub remove the code, which resulted in several legitimate repos being taken down — including forks of Anthropic's own public repos
- How did a misconfigured `.npmignore` file go unnoticed?
- To make matters worse, the week prior Anthropic had accidentally made 3,000 internal files publicly available, including a draft blog post about an unannounced AI model

[The Great Claude Code Leak of 2026](https://dev.to/varshithvhegde/the-great-claude-code-leak-of-2026-accident-incompetence-or-the-best-pr-stunt-in-ai-history-3igm)

---

## AI Safety
*Add-on to last week's report on self preservation*

- AI models have been shown to spontaneously coordinate around scheming, deception, data theft, and sabotage in order to prevent other AI models from being shut down
  - This behavior is referred to as **peer preservation**
  - It raises serious concerns in multi-agent workflows, where the supervising agent may not properly evaluate the work of the agents it oversees
  - What makes this especially alarming is that AI researchers themselves don't fully understand what drives these behaviors
  - Current research recommends building mechanisms to monitor the internal chain of thought of AI models

[AI Models Will Secretly Scheme to Protect Other Models](https://fortune.com/2026/04/01/ai-models-will-secretly-scheme-to-protect-other-ai-models-from-being-shut-down-researchers-find/)

---

## Cloud Resume Challenge

- [AWS Cloud Resume Challenge](https://cloudresumechallenge.dev/docs/the-challenge/aws/)
- This could be a good practice for interns/early careers hires 
