# Kiro Learnings

## Best Practices 
* When running a session in Kiro, it will attempt to make changes in your code. You will be presented with the options (y/n/t), yes, no or trust. As a general rule of thumb, do not use t (trust). This allows kiro to make automatic changes using a certain tool for the rest of your session. Y (yes) is permitted, as long as you perform your own check of what is being changed.

## Steering Files
Steering files provide Kiro with a list of requirements that are loaded into the context window
* Steering files take up part of the context window 
*  Markdown files that go in .kiro/steering/<file-name>.md

## Important Commands
```!mkdir -p .kiro/steering ```

```!vi .kiro/steering/<use-case>.md```
-then type i to insert text
-esc then :wq

```!vi ~/.kiro/settings/mcp.json
-these are global settings


