# AI Notes — Week of March 23, 2026

## AWS Agentic Security Investments

AWS is investing in developing agentic security solutions and researching strategies for managing hallucinations in AI systems.

## Guardian Agents (Gartner)

"Guardian agents" is a Gartner-coined term describing a mix of AI governance and runtime controls that secure agentic AI activity.

- Ensures agents stay on track, are not hijacked, and remain constrained in their agency
- Guardian agents are expected to be highly disruptive for security vendors — Gartner anticipates they will handle roughly half the work currently done by traditional security tooling
- Recursive trust problem: guardian agents need their own guardians to prevent security risks
- Businesses currently spend less than 1% of their agentic AI budget on guardian agents; Gartner predicts this will rise to 5–7% by 2028

## IntelLM PyPI Supply Chain Attack (March 24)

The `intellm` Python package, used to connect to several LLMs, was compromised when two malicious versions were published to PyPI.

- The malicious versions included a `.pth` file that forced the Python interpreter to execute malware automatically on startup
- The vulnerability was discovered by **Team PCP** through vibe coding — ironically highlighting the security risks of AI-assisted development

### Team PCP

An emerging threat actor group that surfaced in late 2025, specializing in cloud-native infrastructure compromise.

- Targets exposed Docker APIs, Kubernetes clusters, and CI/CD pipelines
- 61% of attacks target Azure, 36% target AWS
- Uses older, well-known attack methods but at a high speed with heavy automation

## Apple's Next-Gen Siri — "Campo" (iOS 27)

Apple plans to release an AI-powered Siri overhaul, internally codenamed **Campo**, as part of iOS 27.

- Designed as a conversational chatbot, similar to a threaded chat in the Messages app
- Intended to analyze personal data and complete tasks within apps
- Apple chose **Gemini** over OpenAI as the underlying provider, citing security considerations
- Consumer sentiment around Apple Intelligence has been lukewarm — many feel Apple has underdelivered on its original AI promises

## Google TurboQuant (March 24)

Google released TurboQuant, a compression algorithm for LLM inference that targets the KV cache (the memory AI models use to track conversation context during generation).

- Shrinks LLM memory usage by 6x and speeds up inference by up to 8x with zero accuracy loss
- No retraining or model-specific tuning required — it's a drop-in optimization
- Practical impact: a long conversation that required ~1,240 GB of memory now needs ~200 GB, enabling cheaper infrastructure or much larger models on the same hardware

## Takeaways from the week

### Working with AI Coding Assistants

- Ask lots of clarifying questions and make requirements clear before generating code
- Spacelift terraform module versioning report:
  - My original fully AI-generated script was ~400 lines with several data accuracy errors
  - Rebuilt by starting simple with `spacectl` commands, validating outputs, then composing into a shell script
  - Final version: ~100 lines with cleaner code, proper error checking, and more consistent data
- Lesson: AI-generated code needs human validation at each step — start small, verify, then build up

### AI-Powered Creativity (Jeremy Utley — "How to Master AI Powered Creativity in Just 13 Minutes") https://www.youtube.com/watch?v=wv779vmyPVY 

- Use AI to identify your own knowledge gaps and generate new ideas
- Try asking AI to ask you questions about your job and experience, then provide 2 obvious and 2 non-obvious suggestions
- Prompt with: *"What do you need to know from me in order to give the best response?"*
- Humans tend to fixate on early solutions, making it hard to reach a creative state — treat AI as a teammate, not just a tool
