# AI News Roundup - 4/17

## Claude Opus 4.7

Users report being able to hand off their most challenging coding work. The model is said to verify its own outputs and follow directions more precisely than previous versions. It was released with safeguards that detect and block requests indicating prohibited or high-risk cybersecurity uses.

It's a direct upgrade from 4.6, but the updated tokenizer changes how the model processes text — the same input can map to 1.0–1.35x as many tokens depending on context type, which can affect real-world costs.

The new "xhigh" effort setting is designed to review code more thoroughly, flagging certain areas for closer attention.

---

## Claude Design — Launched April 17

An Anthropic Labs product that lets you collaborate with Claude to create polished visual work like designs, prototypes, slides, one-pagers, and more. Available in research preview for Pro, Max, Team, and Enterprise subscribers. Powered by Claude Opus 4.7.

With access, Claude Design can apply your visual team's design system to every project automatically, keeping output consistent with the rest of your company's work. Use cases so far include pitch decks/presentations, marketing and social media visuals, and product feature flow mockups.

During onboarding, Claude can build a design system for your team by reading your codebase and design files. You can also import images and documents from anywhere and access fine-grained controls. Collaboration with others in your organization is supported.

When a design is ready to build, Claude packages everything into a handoff bundle that can be passed to Claude Code with a single instruction.

---

## AI in Movies

### As Deep as the Grave

[Trailer](https://www.youtube.com/watch?v=Oem19BTzlDw)

A new film featuring an AI-generated performance from Val Kilmer as Father Fintan, a Catholic priest and Native American spiritualist.

Kilmer was originally cast in the role in 2020, five years before his death, but was too ill to make it to set. He died on April 1, 2025, from pneumonia, with underlying causes including squamous cell carcinoma at the base of his tongue. The film was previously titled "Canyon of the Dead" and production was delayed in part due to COVID.

The film's writer designed the role around Kilmer, and his family felt the project was very important to him. Kilmer is featured in a significant part of the film — both in his younger and older years — with his AI-generated voice created by UK-based company Sonantic using his existing recordings.

---

## OpenAI Codex — April 16

Connected to your ChatGPT account, Codex works across multiple surfaces and can run locally while plugging into your existing tools. It uses a pay-as-you-go model for teams.

Features include automated PR reviews, continuous vulnerability scanning, more thorough designs, comprehensive testing, and high-signal code review. Codex can also work unprompted, picking up routine tasks like alert monitoring, CI/CD, and more.

---

## Gemini

Gemini in Chrome is rolling out a new feature called Skills, which lets you save and reuse your favorite prompts in the side panel. A set of premade Skills is also being rolled out.

For image generation, Personal Intelligence now gives Gemini an understanding of your preferences from the start using Nano Banana 2. You can type prompts like "generate a picture of my dream house" and it will create the image using data from the Google apps you're connected to. Gemini can also use images of you and others from your Google Photos library.

**Privacy note:** Google says it does not directly train its models on your private Google Photos library, but rather trains on limited information like the model's responses. Connecting Google apps to Gemini remains an opt-in experience.

---

## Kiro CLI 2.0

Kiro CLI 2.0 ships three major updates:

**Headless mode for CI/CD** — Generate an API key, set it as an environment variable, and Kiro CLI runs fully programmatically. You can pipe inputs, script outputs, and integrate it directly into CI/CD pipelines or build scripts — no user interaction required. This enables end-to-end automation like generating and publishing pull requests or running troubleshooting workflows hands-free.

**Native Windows support** — Kiro CLI now installs natively on Windows, removing the need for workarounds like WSL. You can use Kiro agents directly in the Windows Terminal app to build features, automate workflows, and trace bugs.

**New TUI (terminal UI) is now the default** — The refreshed terminal UI graduates from experimental to the default experience. Key additions include a new subagent monitor (ctrl+g) that lets you track each subagent's full trace and status in real time, and a live task list that updates as the agent works through steps. The classic UI is still accessible via `kiro-cli --classic` if needed.

Subagents are particularly useful for parallelizing work while keeping the parent agent's context clean — the new monitor makes it easy to follow the designer → implementer → reviewer loop as it runs.
