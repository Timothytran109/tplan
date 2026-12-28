# Plain spec (projects without tstack)

Write `docs/specs/<feature>.md`:

    # Spec: <feature>
    ## Goal
    ## Acceptance criteria
    ## How to check the real result
    ## Out of scope
    ## Limits
    ## Assumptions
    ## Left to the builder
    ## Open questions

Then give the user this message for a new session of their coding agent:

    Read docs/specs/<feature>.md and build it. The spec says what must be true. How to build it is your choice.
    Make a short plan first and wait for my OK. Work on a new branch. When you finish, show me each acceptance
    criterion and the evidence that it is met. Then add 3 to 5 lines to docs/planning/learnings.md: what surprised you,
    and what the spec missed.
