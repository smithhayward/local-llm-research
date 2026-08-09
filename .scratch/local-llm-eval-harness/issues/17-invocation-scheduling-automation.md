# Scheduled/automated invocation of the test-runner and judging pass

Type: grilling
Status: resolved

## Question

Ticket 08's test-runner and ticket 11's judging pass are both deliberately manual invocations for now. Does this spec need to design a scheduling/automation layer (e.g. something like n8n) on top of them, or does manual invocation stand as the final answer?

## Answer

**Manual invocation stands; no automation layer is spec'd here.** The user now knows enough about n8n that wiring a scheduled/automated trigger around the existing CLI-driven test-runner and judging pass would be trivial to bolt on later, outside this spec, if it's ever actually wanted. There's nothing here worth designing in advance — the underlying scripts (ticket 08, ticket 11) are already plain CLI invocations, which is exactly what a tool like n8n needs to drive them; no interface changes are implied.

Clean close, no revisit trigger, matching [Locally-running app justification](./issues/15-locally-running-app-justification.md) and [Code reasoning as a future core-suite category](./issues/16-code-reasoning-category-closed.md)'s close style.
