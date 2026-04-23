# AI News Roundup 4/22

## Mythos Updates - 4/22
[BBC](https://www.bbc.com/news/articles/cy41zejp9pk)
[Yahoo Finance](https://finance.yahoo.com/sectors/technology/article/anthropic-investigating-report-of-unauthorized-access-of-powerful-mythos-model-160312301.html)

- A small group of people gained access to Claude Mythos
- This was most likely through misuse of access; Mythos has been released to some tech and financial companies, but this relies on those companies making sure their access is tightly controlled
- No breaches detected but it has been reported that this group of users accessed Mythos through various methods, including "one person's access to Anthropic via a third party vendor they worked for"
- BBC article is pretty vague about who got access


## SpaceX/Cursor Deal - 4/23
- SpaceX is offering a 60 billion dollar deal to acquire Cursor or 10 million for the work they produce together
- SpaceX acquired xAI in February of this year
- This deal is said to be mutually beneficial: SpaceX gains Cursor's coding abilities and Cursor gets access to SpaceX's compute infrastructure to build its own model, rather than relying on ChatGPT or Claude.

## [Oracle](https://www.forbes.com/sites/jonmarkman/2026/04/06/oracles-massive-30000-layoff-as-ai-spending-surges/) 
- Oracle was said to layoff 20,000-30,000 employees at the end of March through an email with no prior notice
- 3 weeks before this, Oracle reported its best organic growth quarter in 15 years
- Oracle has committed to an aggressive AI infrastructure buildout requiring $15 billion in capital spending for fiscal year 2026 alone
- Oracle's stock has gone down significantly as they have raised a lot of debt to fund the expansion
- Divisions focused on legacy software maintenance, on-prem support, and traditional SaaS operations saw the deepest cuts
- Teams working on Oracle Cloud Infrastructure, AI services, and next-generation data center technology were largely spared and in some cases were actively hiring
 
## ChatGPT Images 2.0 Model
- OpenAI's new image generation tool, designed for higher-fidelity text rendering and layout control
- The model is accessible via the API gpt-image-2
- OpenAI declined to answer a question in a press briefing this week about what kind of model is powering ChatGPT Images 2.0 (did not confirm whether it uses a diffusion, autoregressive, or hybrid approach)
  - autoregressive (AR): generate data sequentially (token-by-token), offering high-speed coherence for text; great for sequential data and language generation
  - diffusion models: create data by iteratively refining noise, excelling at high-fidelity image generation but slower; great for image/video generation
  - hybrid approaches: hyrbrid models use an AR mechanism to "plan" or create a "skeleton" of the output, which the diffusion model then fills in or refines with high precision, often in parallel