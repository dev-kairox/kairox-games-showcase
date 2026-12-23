# How I use AI to build Kairox

I direct the project and AI agents do much of the building. I choose the games, set the rules, approve each
game plan and its look, and playtest. The agents plan, code, make art and run checks inside a workflow I set up.

```mermaid
flowchart TD
  I["Idea (me)"] --> P["Game plan (AI)"]
  P --> G{"Approve plan? (me)"}
  G -->|changes| P
  G -->|yes| S["One art sample (AI)"]
  S --> A{"Approve look? (me)"}
  A -->|new direction| S
  A -->|yes| B["Code, art and simulated games (AI)"]
  B --> T["Playtest (me)"]
  T -->|feedback| B
  T -->|lessons| R["Shared rules for every game"]
```

## Who does what

| Me | AI |
| --- | --- |
| Pick the game ideas and features, then approve the game plan | Turn an idea into a full plan: phases, scoring, timers, screens |
| Approve or reject the art style | Generate the art to match the approved sample |
| Set the design rules | Write the code and follow those rules |
| Playtest in person and give feedback | Fix, refactor, run simulations and update the docs |

## The setup

1. **One rulebook.** A single `AGENTS.md` file tells every agent how the project works, so I don't repeat myself.
   [See part of it](ai-workflow/agent-rules.md).
2. **Reusable skills.** Repeated jobs, such as planning a game or making assets, are written down once as step-by-step
   instructions. [See the game plan skill](ai-workflow/game-plan-skill.md).
3. **One sample first.** An agent makes one picture and stops. Nothing else is made until I approve it, which saves time
   and keeps each game's style consistent.
4. **Prompts are saved like code.** Every art prompt lives in a file with its style guide, so a picture can be remade
   or changed later. [See a real one](ai-workflow/art-prompt.json).
5. **Bots test the rules.** Several games can play 1,000 simulated matches by themselves to catch crashes and
   stuck rounds before anyone sits down to play.
6. **Lessons become rules.** When I correct something that matters everywhere, it goes in the rulebook for every game.

## An example: the Cosmic Loop cast

<img src="ai-workflow/cosmic-loop-cast.webp" width="840" alt="The eight alien characters of Cosmic Loop">

I approved the look from an early sample. Then two more characters came back too similar, one with the same face and
one with the same grin, so I rejected them and had them redone. I also asked for a different outfit on each alien.

## Tools

| Tool | Used for |
| --- | --- |
| Claude Code | Planning, code, checks, docs and the trailer |
| Codex image generation | Game art |
| Nano Banana Pro | Backup image generation |
| Google Lyria | The Kairox theme music |

Not everything is AI-made. Sound effects come from licensed libraries such as the Sonniss GDC bundle, along with
open-source fonts and icons.
