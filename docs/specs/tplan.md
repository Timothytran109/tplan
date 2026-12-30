# Spec: tplan

## Goal
A planning skill in its own private repo. It interviews the user about an idea, helps them choose how the
workflow runs, and writes short specs that tstack builds from in a fresh session. It can also write specs for
other workflows.

## Acceptance criteria

Interview
1. Every session starts by restating the user's goal in plain words and waits for a correction or a yes.
2. In a project with code, it reads what exists before asking anything, and never asks what the code can answer.
3. It reads `docs/planning/learnings.md` from earlier builds, if there is one, and applies it. The handoff message asks
   the build session to add to that file.
4. It then runs Matt Pocock's installed `grilling` skill. If that skill is missing, it stops and says how to install it.
5. It asks product questions in plain words. It asks a technical question only when the answer affects cost, privacy,
   accounts, or something hard to undo. Other technical choices are left to the lead.
6. After every round, the answers are in `docs/planning/<feature>.md` before the next round is asked. A new session
   given only that file continues without repeating a settled question.
7. When the user is unsure about a screen or flow, it offers a throwaway mockup.
8. When the chat gets long, it finishes the round, saves, and tells the user to continue in a new chat.

Planning mode
9. For a whole app, it asks which mode the user wants:
   - Full Self-Coding: a one-page app plan and a finished spec for every feature, before building starts.
   - Step by step: a one-page app plan and a spec for the first feature. The user returns to add each later spec.
10. The app plan, `docs/planning/app-plan.md`, says what the app is, who uses it, and the features in build order.
11. A single feature skips the app plan.
12. Before writing a spec, it suggests what to cut or save for later. The user decides. What is cut
   goes under Out of scope.

Second opinion and research
13. A model from the other provider gives its own view of the plan. For a whole app this happens twice: after the
    first round, on the direction, and before handoff, on the finished plan. For a single feature it happens only when
    the user asks. The user can ask at any time.
14. The second model gets the idea and the user's answers first, and gives its own view before it sees tplan's
    recommendations. It then names the weakest points and one real alternative. "No serious objection" is a valid
    answer.
15. tplan shows only the disagreements that would change the plan: both views, what each costs, and which one it now
    recommends. The user decides. Back-and-forth between the models happens only in room mode.
16. If the other provider cannot be called, tplan gives the user a message to paste into its app and uses the pasted
    answer. It never presents a second Claude session as an independent view.
17. It looks up facts itself, with sources, instead of asking the user. It uses built-in web search by default.
18. For a question that needs deeper research, it writes a question to paste into Perplexity. If Perplexity tools are
    connected, it may call them instead, after the user approves paid calls for that session.
19. Research is saved as a short note with links in `docs/planning/`, not pasted whole into the chat.

Room mode (Claude Code on the Mac)
20. The user can open a room for one question, where Claude and Codex both take part in the same chat. Only the user
    starts it. tplan may suggest it for a big decision.
21. In round 1, Claude saves its answer before calling Codex, and Codex answers without seeing it. Then each reads the
    other's answer and replies once. In later rounds, each replies once to the other and to the user.
22. Every message is shown with the name of the model that wrote it. Codex keeps the same session for the whole room
    and can only read files.
23. After each round, the room lists what is agreed and what is still open. The user can answer, continue or decide.
24. A question gets at most 3 rounds. The room closes earlier when nothing important is open or a round adds no new
    argument. At the limit, it shows both final positions and a recommendation. Only the user can add a round, one
    at a time.
25. The decision, the reason and the strongest argument against it are saved in the planning file.
26. The user can paste a Perplexity answer into the room, and both models see it.

Spec
27. A spec for a tstack project fills only the user's sections of that project's `docs/specs/SPEC-TEMPLATE.md`.
28. A spec says what must be true, never how to build it, unless the user made that technical choice. Every
    acceptance criterion has a "How to check" line: an example to try and what the user should see.
29. Hard-to-undo choices the user made are listed in the spec with their reasons.
30. tstack's rules and template are read from tstack each time, never copied into tplan.
31. For a project without tstack, it writes a plain spec that any coding agent can follow.

Settings
32. After the interview, it recommends a maturity and a check-in level, with reasons. Other run settings show their
    default or "lead decides". The user can change any of them. It also lists five teams, from
    "lead decides" to several builders and reviewers, recommends one, and the user picks. Required reviews always stay.
33. The user alone decides Full Self-Coding and the critical folders. tplan writes both to the project's `AGENTS.md`.

Check and handoff
34. The finished plan is checked for gaps, contradictions and criteria that cannot be checked: by the second model for
    a whole app, by tplan itself for a single feature.
35. For a new app, after the user approves the spec, tplan sets up the project with tstack's own installer and fills in
    `AGENTS.md`. The user makes the first commit to `main`.
36. It ends with one message to paste into a new tstack session. The message names the files to read and assumes
    nothing from the planning chat. tplan never builds the app or starts the build.

Changes later
37. The spec file is the single source of truth. Before a feature is being built, the user changes it through tplan.
    If `.workflow/TASKS.md` shows that it is being built, tplan leaves the spec alone and gives the user a message for
    the lead.

Where it runs
38. The same skill works in Claude Code on the Mac and in a claude.ai cloud chat. If a step cannot run in the cloud,
    it says so and gives the step to do on the Mac.

## Real-result check
Plan the usage tracker, a small app that charts the user's AI tool usage, with tplan in Claude Code on the Mac:
1. Stop after round 2, open a new session, and continue from the saved file. No settled question is asked again.
2. Finish the spec and paste the handoff message into a new tstack session. The lead reaches a task plan without
   asking for anything the planning chat already answered.
3. Get a second opinion from Codex, and check that at least the two views and a recommendation are shown.
4. Open a room on one real question. Check that Codex's first answer was given without Claude's, that Codex remembers
   round 1 in round 2, and that the decision is in the planning file.
5. Repeat one short interview in a cloud chat and confirm that the files reach the project's GitHub repo.

## Out of scope
- Building apps or starting the build.
- A separate chatroom app, and room mode in cloud chats.
- Files for other named workflows. The plain spec covers them until one is in use.
- Removing tstack's `/spec`. It stays for planning directly in tstack.

## Constraints
- One skill with short instructions. Details for tstack and for plain specs are separate files, opened only when needed.
- Ideas taken from pstack (`in-your-own-words`, `reframe`, `experience-first`) are written as short steps, with
  credit and the MIT license where text is copied. `reframe` is optional and offered only for whole apps.
- No scripts unless a criterion cannot be met without one.
- Commits to a project go on a branch, never on `main`.
- Perplexity stays optional. Its API is billed separately from a Perplexity subscription.
- Creating a GitHub repo, spending money or creating an account needs the user's approval each time.

## Maturity
standard

## Run settings
Check-in level (involvement, authority, reporting): approve the plan once, then report at the end
Pace (speed or economy at equal quality): economy
Learning (on or off): off
Web (cached or off): cached
Models (optional; named models are binding):

## Assumptions
- tstack can build several specs in order on one feature branch, with one merge approval at the end. Its rules allow
  this on paper, but it has not been tested. Test it before relying on Full Self-Coding for a whole app.
- In a cloud chat, the skill is added to the user's Claude account, and the tstack repo is readable through GitHub.
- A "long" chat means about 100,000 tokens. The agent can only estimate this, so saving after every round is the real
  protection.

## Open questions
None.

## Build notes
Built directly in the planning chat, not through tstack, so the lead's sections of the template are left out.
