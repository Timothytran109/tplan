# tplan

A planning skill. It interviews you about an app or feature, brings in a second model for pushback, and writes a short
spec. [tstack](https://github.com/Timothytran109/tstack) or another coding agent then builds from that spec in a new
session.

    your idea -> interview -> saved answers -> settings -> spec -> new session builds it

## Use it

| Say | What happens |
|---|---|
| `/tplan I want an app that ...` | Starts a plan (`$tplan` in Codex) |
| `/tplan continue <feature>` | Picks up from the saved answers in a new chat |
| "Get a second opinion" | Codex gives its own view, then attacks the plan |
| "Open a room on <question>" | You, Claude and Codex talk it through, up to 3 rounds |
| `/tplan change <feature>` | Updates a spec that is not being built yet |

When you plan for tstack, tplan also asks which team should build it: the lead alone, the lead with one builder, the lead
with a builder and a reviewer, several builders and reviewers, or "lead decides".

## Install

On the Mac, once:

    git clone https://github.com/Timothytran109/tplan ~/Projects/tplan
    mkdir -p ~/.claude/skills ~/.agents/skills
    ln -s ~/Projects/tplan/skills/tplan ~/.claude/skills/tplan
    ln -s ~/Projects/tplan/skills/tplan ~/.agents/skills/tplan

To update: `git -C ~/Projects/tplan pull`.

It needs Matt Pocock's skills plugin (for `grilling`), and tstack at `~/Projects/tstack` when you plan for tstack. Second
opinions and rooms need the Codex CLI, signed in.

For claude.ai chats, zip the `skills/tplan` folder and upload it as a skill in your Claude settings. Upload it again
after an update.

## Credits

- The interview is [Matt Pocock's](https://github.com/mattpocock/skills) `grilling` skill, used from his plugin.
- Restating the goal, teaching the expert words and cutting scope are ideas from Lauren Tan's pstack
  (`in-your-own-words`, `reframe`, `principle-experience-first`), rewritten here.
