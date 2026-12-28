# Second opinions and rooms

The second model comes from the other provider: Codex when you are Claude, Claude when you are Codex. Never present
another session of your own provider as an independent view.

If you cannot call it (a cloud chat, not signed in, no allowance left), write a self-contained message for the user to
paste into the other provider's app, and use the answer they paste back.

## Calling Codex

Tell the user which model you use. Pick the strongest one that `codex debug models` lists, and pass it with `-m`.
Keep your files in a new temporary folder outside the project. Shell variables may not last between calls, so note the
folder's path and use it in full.

First message:

    codex exec --json --sandbox read-only --skip-git-repo-check -C <project> -m <model> \
      -o <tmp>/codex-1.md - < <tmp>/prompt-1.md > <tmp>/events-1.jsonl

Its session ID is the `thread_id` in the `thread.started` line of `events-1.jsonl`. Later messages keep the memory and
the read-only limit:

    codex exec resume <thread_id> --json --skip-git-repo-check \
      -o <tmp>/codex-2.md - < <tmp>/prompt-2.md > <tmp>/events-2.jsonl

If a call fails, show the error in one line and offer the paste route.

From Codex, call Claude with `claude -p --tools "Read,Grep,Glob" --output-format json < <tmp>/prompt-1.md`, and continue
with `--resume <session_id>` from its output.

## Second opinion

When: for a whole app, after the first round and on the finished plan. For a single feature, when the user asks.

1. **Blind view.** Send the goal and the path of the planning file. Ask: "What would you build, and what would you
   decide differently? Do not edit files." Leave out your own recommendations.
2. **Pushback.** In the same session, send your recommendations or the spec. Ask for the weakest points, one real
   alternative, and any gap, contradiction or criterion that cannot be checked. Say that "no serious objection" is a
   valid answer.
3. **Report.** Show only the disagreements that would change the plan: both views, what each costs, and which one you
   now recommend. Change your mind when the argument is better, and say so. The user decides.
4. Save the outcome under Second opinions in the planning file.

## Room

One question, with you and the second model in the same chat. Only the user opens it.

**Round 1**
1. Write your answer to a file in the temporary folder. Do not show it yet.
2. Send the second model the question and the planning file's path. Do not mention that you have answered.
3. Write your reply to its answer. Then send it your first answer and ask for one reply.
4. Show all four messages in order.

**Rounds 2 and 3**
Send the user's message and yours to the second model, and show its reply.

**In every round**
- Start each message with the speaker's name. Quote the second model's own words, shortened only if you say so.
- Ask both sides for the strongest case, not for agreement. A side changes its mind only by naming the argument that
  changed it.
- End with two short lists, "Agreed" and "Still open". The user can answer, continue or decide.
- If the user pastes a Perplexity answer, send it to the second model too.

**Closing**
Stop when nothing important is open, when a round adds no new argument, or after round 3. Then show both final positions
and your recommendation. Only the user can add a round, one at a time.
Save the decision, the reason and the strongest argument against it in the planning file.
