# Code reasoning as a future core-suite category

Type: grilling
Status: resolved

## Question

Ticket 03 deferred code reasoning as a possible future core-suite category (not banned, usable as an ad-hoc probe meanwhile), pending checkable-code mechanics this map hadn't resolved. Now that it's being revisited: does code reasoning become a formal core-suite category, or does it stay out of the fixed suite?

## Answer

**Stays out of the core suite — cleanly closed, not deferred.** The user's early manual testing of local models on coding tasks (outside this harness, via LM Studio/Cline directly) was unsuccessful, so there's no expectation code reasoning is worth formalizing into the fixed, comparable core suite right now. This isn't blocked on checkable-code mechanics anymore — it's a decision not to pursue the category, full stop, for the current model roster/hardware tier.

Ad-hoc probing remains available if the user wants to poke at a specific model's coding ability: either the existing ad-hoc logging convention, or a new one-off task type invoked outside the core suite, per this map's Destination (core suite + lightweight ad-hoc convention). No new mechanics are being speced here to support that — it uses whatever ad-hoc already provides.

No revisit trigger named, matching [Locally-running app justification](./issues/15-locally-running-app-justification.md)'s close style — if results improve or the roster changes enough to make this worth another look, that's a fresh call for a future session, not a condition this ticket predicts.
