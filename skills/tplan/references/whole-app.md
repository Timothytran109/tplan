# Whole apps

1. Ask which mode the user wants:
   - **Full Self-Coding:** plan every feature now, and tstack then builds them all. It still stops for approval before
     spending money, using real data, going online or merging to `main`.
   - **Step by step:** plan the app on one page and write the first feature's spec. The user comes back for the rest.
2. Offer, once, to teach the expert words for the idea. If the user accepts, give 5 to 8 terms that would change what
   gets built, each with a plain meaning and the part of the idea it names. Then restate the idea with those words.
3. Interview about the app as a whole, and write `docs/planning/app-plan.md`, one page at most:

       # App plan: <app>
       Mode: Full Self-Coding | step by step
       ## Goal
       ## Who uses it
       ## Features, in build order
       1. <feature>: one line, and its spec path once written
       ## Later
       ## Settled
       ## Open
       ## Second opinions
       ## Settings

   Put the feature that proves the idea first. Each feature must be useful or testable by itself.
4. Run the interview and spec steps per feature: all of them for Full Self-Coding, only the first for step by step.
   Suggest a new chat for each feature after the first. The app plan carries the shared decisions.
