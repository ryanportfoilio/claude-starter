# Grading findings in design documents and specs

Read when the reviewed change includes a design document or spec: prose that describes a contract, not code or tests. This rule takes precedence over Step 6's goal-based downgrade (another code path, a rare input, a small performance cost, extra compatibility) for those findings; code findings keep that downgrade.

- A missing or wrong contract (message and file formats, guarantees, limits, decisions, what a test must prove), a broken guarantee, a false claim, or a test that as described would pass with its feature missing is graded by its impact, from 🟢 for a low-impact defect up to 🔴.
- A request for more test staging or implementation detail that does not change what a test proves (timings, queue filling, fixture choreography, which internal function to call) is 🟢 at most, and its fix belongs in the change that builds the feature.
- So is a case that needs two rare events at once, breaks no stated guarantee, ends in nothing worse than a delay that recovers on its own or a clean refusal, and names no missing or wrong contract, false claim or ineffective test.
- Security, auth and data-loss findings keep their impact severity.

Asking a document for staging detail makes it grow round after round without converging; when a fix would add more text than it settles, prefer the shorter fix.
