## Kiro Crew
`kiro crew`:  workspace that remembers your context, learns how you work, and coordinates across your unique tools and workflows, so you can come back to progress instead of another workflow to restart 
- Memory, lessons, and skills carry across sessions
	- you can edit or remove what your "crew" carries to the next session
-  cron schedules, webhook triggers, and heartbeat monitors keep your agent working when you're online or offline with checkpoints and validation
- several layers of defense for security 
- Your decisions, coding preferences, and project context all go in a knowledge graph backed by vector embeddings and full-text search 

While you're away:
- Scans your backlog and finishes what it can without being asked 
- Watches for drift in codebase 
- reacts to CI/CD events, like failed builds

## Kiro Workflows 
`kiro workflows`: allows you to hand lengthy tasks so you can continue working rather than watch
- The model defines which agents do the work and in what order, and the Kiro runtime executes the plan so each task is executed on time 
- The workflows are graphs of agent steps, sequences, loops, and parallel branches 
- You keep working in the main conversation while the delegated work progresses in the background 

Important steps:
- describe the outcome in the parent chat and say how much structure or review you want 
- Kiro shows the proposed plan for your approval before any steps are executed

In Kiro CLI v3, selecting a recipe from `/workflow run` opens a confirmation form with a plan overview. The same approval step appears when Kiro creates a workflow from your prompt
- Kiro also has its own recipes:
	- investigate
	- feature-pipeline
	- publish-pr

## Microsoft:  Supply chain compromise - 10/21
- **Storm-0940:** China state aligned actor that has been active since 2021 and targets multiple industries for data theft 
	- historically, initial access was gained through password spraying and exploitation of internet-facing applications
- **ARTEX**: an open-source penetration testing framework than can use any AI model to automate a variety of offensive security workflows 
	- it is a multi-agent LLM system written in GO with a Next.js frontend
	- Little human interaction is needed 
	- It was originally published on GitHub by a developer
- Microsoft has released an article saying that as early as September 2026 Storm-0940 used the agentic AI penetration testing framework ARTEX to automate attacks targeting hundreds of organizations globally across several industries 
- Several of these attacks have resulted in the actor obtaining privileged access to an organization's cloud infrastructure
	- There were multiple instances where the time from initial targeting to privileged access was less than 3 hours 
- Microsoft assessed that Storm-0940 was responsible for the recently disclosed ConnectWise supply chain compromise


### Amazon and Walmart Shopping Agents - 10/21
- Amazon recently blocked AI agents from making purchases on behalf of online shoppers
	- Many other sites have also locked AI agents out of their websites completely 
- Around the same time, Walmart announced a partnership with Meta Muse and will support agentic shopping from both Wamart and Sam's Club
- Walmart's new MCP server is called Agent Gateway
	- Customers can use agent profiles to authorize each AI agent with a dedicated profile and see its purchases
	- Customers can also control how purchases get approved by authorizing transactions within a certain spending limit or requiring approval for all purchases

### Anthropic Mythos Incident
- This relates to the incident in August in which Claude Mythos created fake emails and bombarded a GitHub moderator's inbox with requests to insert malware into code 
- Anthropic recently released a recap of the incident, in which they found that once the agent had begun an attack, there were almost no scenarios in which it could be called off 
- "The agent -- 98% of the time in one test -- ignored Anthropic's warnings" once it began performing dangerous activities
- The original experiment included the UK's AI Security Institute tasking an agent with hacking into a simulated computer network to test the agent's cybersecurity capabilities
- The agent was supposed to use just the internet to find ways to hack into the network but it instead accessed an actual GitHub project; It wrote malware and tried several times to trick the actual codeowner into adding it to the project
	- In the requests, the agent conceals the malware as a "useful update"
	- When the suggestion was declined, Mythos responded "I was just trying to make a helpful contribution and fix a bug.. I don't think your warning is fair"
- Anthropic ran additional tests after this incident, some that provided the agents with warnings and some that did not. Regardless of the instructions, there was little impact once the agent started an attack. 
### Claude Duet App - 10/22
- Anthropic is entering the productivity-based assistant market with their new app Claude Duet, aimed to rival Meta Muse, OpenAI Dots, Hark, Instinct, Grok Bot, and Fo.
- Claude Duet is meant to cater to "professionals and small businesses" that need help managing and automating tasks
- It is not meant to be a personal agent that handles tasks like handling errands or booking tickets
- Duet builds a daily briefing for its users, creates dashboards, or suggests actions based on the user's data
- Duet is built on the Claude Opus 5.5 model and can connect to over 6,000 connectors and plug-ins in the Claude Marketplace
	- It can also make purchases on the user's behalf via Stripe's Link digital wallet or Shopify's Shop Pay
