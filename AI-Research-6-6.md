# AI Research 6/5

## Anthropic's Project Glasswing - 6/2 (On Anthropic website)
- In early April, 50 initial partners were granted access to the Claude Mythos Preview to scan their codebases for vulnerabilities. 
- Anthropic says that these partners have found 10,000 high or critical security flaws.
- In the coming weeks, Project Glasswing will be extended to 150 more organizations in over 14 countries that will need to meet certain security requirements before gaining access.
- Anthropic states that the group covers several industries that weren't well represented in the initial cohort, such as power, water, healthcare, communications, and hardware. The commonality between these organizations is that an attack on their codebase would be catastrophic, and could affect more than 100 million people.

## [Microsoft Stout - 6/2](https://www.microsoft.com/en-us/microsoft-365/blog/2026/06/02/introducing-microsoft-scout-your-always-on-personal-agent/)
- Microsoft introduced Microsoft Scout, an always-on enterprise agent built on OpenClaw.
- Scout is integrated across the Microsoft 365 apps, and the user interacts with it via Teams.
- It can coordinate meetings, flag emails, and help you identify upcoming deliverables/block out time. 
- This feature is now in private preview to certain users/organizations.


## [Meta - 6/4](https://techcrunch.com/2026/06/04/meta-rolls-out-a-new-ai-creator-assistant-on-facebook/)
- Meta announced that it is introducing a new AI creator assistant on Facebook that will give creators personalized recommendations based on their content style, performance, community, and goals. 
- Creators can ask questions about their content, rather than digging through numbers and charts. 
- The AI assistant can answer follow up questions on a topic and help brainstorm ideas for new content based on what's trending. 
- Right now, the assistant is being rolled out to creators in the US, Canada, and India. 
- Meta also announced that is is introducing AI-translated reels.  
- Additionally, Meta is trying to keep creators active on Facebook as they compete with Youtube and TikTok. 

## [Apple's WWDC and Siri Revamp - 6/4](https://techcrunch.com/2026/06/04/what-to-expect-from-wwdc-2026-siris-highly-anticipated-revamp-and-apple-intelligence-updates/)
- Apple's Worldwide Developers Conference (WWDC 2026) kicks off on Monday at 12:00 CT, which will be streamed on the Apple Developer App, the Apple website, and the Apple Developer Youtube channel. 
- The most anticipated announcement is an AI upgrade to Siri, turning it into more of a conversational context, which will leverage Google Gemini.
- Bloomberg leaked photos of a new Siri app.
- A new visual intelligence section is anticipated to be introduced in the camera app, which will use Google Image Search.
- A new bill splitting feature on Apple Wallet is also rumored to be announced at the conference.

## [Nate'a Newsletter on Opus 4.8 - 6/3](https://natesnewsletter.substack.com/p/opus-48-benchmark-model-selection)

- Nate talks about how the release of Opus was not long-awaited, but rather strategically timed with Anthropic's funding announcement; like a placeholder release to show that they're making progress and still in the race 
- Opus is not a daily driver because it does not work predictably when you scale up reasoning effort
  - High is often a better reasoning scale than max (for Opus 4.8) which can be confusing - see [vending bench](https://andonlabs.com/evals/vending-bench-2)
  - 4.8 thinks to itself for awhile to the point that it is often overthinking
- Opus 4.8 has a new feature called workflow; it breaks down tasks into several parallel subagents then verifies the outputs before returning the output to the user. 
  - Very high token usage 
  - Ultrathink feature thinks for longer but has an even higher token usage 