# Locally-running app justification

Type: grilling
Status: resolved

## Question

The map's fog noted this as "revisit once workflow friction is felt" from the current manual CLI-driven workflow (ticket 08's test-runner invoked manually, ticket 11's judging pass invoked manually as a separate command, per ticket 10's skills-assemble-then-human-executes gate). Now that it's being picked up: does a locally-running app (some kind of persistent UI/service beyond the CLI scripts) ever become justified for this harness, and if so — under what conditions, and what would it cover (e.g. run monitoring, roster/registry editing, browsing records) versus what stays CLI/script-only per ticket 10's policy?

## Answer

**No locally-running app.** Nothing in this harness has been built yet — the user's only hands-on model interaction so far has been manual, via LM Studio directly or Cline in VS Code — so the "workflow friction" the original fog note was waiting on hasn't had anything to be felt in yet. This is a clean close, not a deferred re-check: once the test-runner and judging pass exist as agentic skills that call `lms`/a wrapper CLI (ticket 10's existing skills-assemble-then-human-executes gate), that's sufficient and the user is fine ruling out a web UI for this system at this time. No revisit trigger is being named — if real friction shows up later once the harness is actually in use, that's a signal for a fresh effort to pick up, not a condition this ticket needs to predict.
