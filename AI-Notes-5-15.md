## [AI Case Study: Poppy - 5/13](https://techcrunch.com/2026/05/13/poppy-debuts-a-proactive-ai-assistant-to-help-organize-your-digital-life/)
- A new app called Poppy organizes your calendar, email, messages and other sources into a single dashboard.
- Users can share various services with the app and it uses that data along with AI to guess what's important to the user based on what's going on in their life. 
- It provides proactive suggestions:
  - If you're near a park and you have a 30 minute break between meetings it might suggest you take a break.
  - If you're planning a brunch with a friend who has mentioned their food preferences in a previous communication, it can factor in that information and suggest restaurants.
- Poppy can track your flights and alert you when they have changed or remind you to take your medication
- Possible future issue as it uses a Mac app to access iMessage and apple generally doesn't allow third-party apps to access iMessage.

_Personal thoughts:_
- Free trial for a week is offered
- Can't connect to your messages without having a Mac.
- Limited apps that can be connected
- The app can highlight important updates in your gmail, track flight information, and access the Health app on iPhone.
- The chat is over messages (iMessages/WhatsApp)

## [Anthropic/PwC Partnership](https://finance.yahoo.com/sectors/technology/articles/anthropic-expands-partnership-pwc-pushes-130101877.html)

- PwC and Anthropic announced a major expansion of their alliance partnership - This partnership will help their efforts to embed AI into the underlying infrastructure of large companies 
- The partnership will focus on three areas: helping engineering teams build agentic AI tools for clients, deploying AI across the dealmaking process, and reinventing clients' underlying operating models with AI.
- PwC will train and certify 30,000 US employees in Claude Code and expand the product to its global workforce of 364,000. The two companies are going to establish a joint Center of Excellence. 
- Anthropic says that the company once took 10 weeks for insurance underwriting, and they now take 10 days for the same tasks.

## [Gartner on AI Agents - May 11](https://www.gartner.com/en/newsroom/press-releases/2026-05-11-gartner-says-lack-of-semantics-causes-inaccurate-artificial-intelligence-agents-and-wasted-spending)
- Gartner warns about neglecting semantics, leading to inaccurate AI agents, wasted spending, and increased vulnerabilities: "AI Agents need to understand the context inputs in each step of the agentic workflow to deliver accurate responses at an optimal cost."
- The importance of semantic representations of data is highlighted as it allows the agent to have a clear understanding of specific relationships and rules within an organization's data. AI agents are far more likely to introduce bias and hallucination without context.
  - _Do we have diagrams/charts in our steering files? Should we look into adding those?_ 
- Gartner predicts that by 2027, organizations that prioritize semantics in [AI-ready data](https://www.gartner.com/en/articles/ai-ready-data) will increase their agentic AI accuracy by up to 80% and reduce costs by up to 60%.

## [Claude Code Usage - May 11](https://www.forbes.com/sites/jonmarkman/2026/05/11/claudes-new-dreaming-feature-builds-self-improving-ai-agents/)
- **The average developer now spends 20 hours a week working with Claude Code**
- Agents can now dream: Anthropic released a research preview of this feature on May 6th:
  - This is a system inside Claude Managed Agents that runs in the background while the agent is not actively working.
  - The system reviews past experiences, identifies patterns, consolidates memory and discards what is no longer useful.
  - The user configures dreaming to review the agent's prior sessions on a regular basis. The agent:
    - Merges duplicate information across sessions
    - Removes outdated entries that no longer apply
    - Highlights recurring patterns like repeated mistakes or specific preferences that a team has established 
    - Recognizes the agent's memory layer so future sessions can build on previous ones
- The output is a curated memory store that the enterprise can either approve automatically or review before deployment. 

## [AWS Mentions](https://aws.amazon.com/blogs/aws/category/artificial-intelligence/)
- Anthropic's native Claude Platform can now be accessed directly through AWS accounts with no separate billing relationships
- On May 14th Amazon Bedrock Advanced Prompt Optimization was announced, a new tool to optimize prompts for any model on Amazon Bedrock
  - The new prompt optimizer takes in your prompt template, example user inputs for the variable values, ground truth answers, and an evaluation metric to use as a guide.
  - You can also provide a lambda function to guide the optimization
  - You can pick up to 5 inference models for which you want to optimize your prompts. This can be used for migration or just updating the performance of an existing model
- On May 6th, Amazon introduces the AWS MCP server, giving AI agents and coding assistants secure and authenticated access to AWS services
  - No additional costs for the MCP server itself
- Kiro tools and extensions - https://github.com/kirodotdev-labs

