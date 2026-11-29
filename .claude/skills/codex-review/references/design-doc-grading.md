# Grading findings in design documents and specs

Read when the reviewed change includes a design document or spec. For those findings this rule replaces Step 6's goal-based downgrade; code findings keep it.

Design documents and specs: report a missing or wrong contract, a broken promise, a false claim, or a test that would pass with its feature missing. Rate requests for more test staging, and rare double-mishap cases that only cause a delay that recovers or a clean refusal, as 🟢; that detail belongs in the change that builds the feature. Security, auth and data-loss findings keep their impact severity.
