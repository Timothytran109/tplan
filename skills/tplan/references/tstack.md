# Planning for tstack

tstack is the user's build workflow. Read its files each time. They change, so never rely on a remembered version.

Find it at `~/Projects/tstack`, or clone `Timothytran109/tstack` from GitHub. If you can reach neither, stop and say so.

| Read | For |
|---|---|
| `docs/specs/SPEC-TEMPLATE.md` in the project, or `templates/project/docs/specs/SPEC-TEMPLATE.md` in tstack for a new project | The spec's sections, and which are the user's |
| `.workflow/LEAD.md` in the project, or `templates/project/.workflow/LEAD.md` in tstack | What counts as critical, and when reviews run |
| `procedures/full-self-coding.md` in tstack | What Full Self-Coding asks, decides and stops for |

Fill in only the user's sections of the template. Leave the lead's sections as the template has them.

## Settings

Recommend a value, with a reason, for the two the lead cannot guess: Maturity (how finished it must be) and the check-in
level (how often the user is asked). List the other settings from the template in one short table, each with its template
default or "lead decides". The user can change any of them. Write "lead decides" as the value where it applies.

Once Full Self-Coding is settled (below), show this list and ask which team should build it. Show all five every time, and mark the one you recommend, with
a reason. Say that more agents use more allowance, and that required reviews stay on whichever the user picks.

| | Team | Good for |
|---|---|---|
| 1 | Lead decides: it picks for each task | Most projects, or when unsure |
| 2 | 1 lead | Tiny, low-risk changes |
| 3 | 1 lead + 1 builder | Prototypes and simple features. Risky tasks still get a reviewer |
| 4 | 1 lead + 1 builder + 1 reviewer | Features where every code task should be checked |
| 5 | 1 lead + multiple builders + multiple reviewers | Large work that splits into separate parts. One reviewer per task |

Write the choice on the `Team` line of Run settings as `lead decides`, `lead`, `lead + builder`,
`lead + builder + reviewer` or `lead + builders + reviewers`. Add the line if the project's template does not have it.
With Full Self-Coding on, tell the user that code always gets a builder and a reviewer, so 2 and 3 act like 4.

Ask separately about two choices that only the user can make. They live in the project's root `AGENTS.md`, not the spec:
- **Full Self-Coding:** on or off. Recommend on for the user's own projects and off for work projects.
- **Critical areas:** what would be hard to undo or notice if it went wrong, such as sign-in, payments or deleting data.
  Ask in those words, then name the matching folders. If the code does not exist yet, write
  `none yet; the lead adds the folder for: <areas>`.

## Set up a new project

Do this after the user approves the spec. The folder needs to be a git repo first (`git init -b main`).

1. Run `~/Projects/tstack/install.sh project <folder>`. It keeps files that already exist.
2. In `AGENTS.md`, set the Full Self-Coding line and the critical zones line. Set lint to `none`. Leave the test and build
   placeholders, because the lead chooses the tools.
3. Show the user what was added. Then give them these lines to run themselves, because tstack does not let agents
   commit to `main`:

       cd <folder>
       git add -A
       ALLOW_MAIN=1 git commit -m "Set up project and plan"

4. Offer to create a private GitHub repo. Create it only after a yes.

In an existing project, commit the planning files, the spec and any `AGENTS.md` change on a `feature/<feature>` branch.

## Handoff message

Give the user one message to paste into a new session opened in the project folder. Fill it in and drop lines that do
not apply:

    You are the lead. Follow .workflow/LEAD.md.
    Build docs/specs/<feature>.md. It is approved. It is on the branch <branch>.
    Before the first task, fill in the test and build commands and any "none yet" critical zones in AGENTS.md.
    Team: <choice>. Follow "Team" in ~/Projects/tstack/procedures/calling-agents.md.
    Values marked "lead decides" are yours to choose. Say what you chose.
    When you finish, add 3 to 5 lines to docs/planning/learnings.md: what surprised you, and what the spec missed.

For Full Self-Coding with several features, use this instead of the second line:

    Build every spec listed in docs/planning/app-plan.md, in that order, on one branch, feature/<app>.
    Finish and check each feature before you start the next, and update .workflow/HANDOFF.md after each one,
    so a new session can continue. Ask me once, at the end, about merging to main.
    Read docs/planning/learnings.md before each feature. If it shows that a later spec is wrong, stop and tell me.

Tell the user that building several specs in a row has not been tested in tstack yet.
