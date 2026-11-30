<!--
Copyright (c) 2026 4dcitygml
Building-data PR template for this city repository.
Pull requests are opened by the city's people. A contributor's proposal
arrives as an issue, and the intake publishes it with a text of its own; this
template is for a PR opened by hand (the city's own changes, bulk
submissions). "Target buildings / scope" and "Summary of changes" are the
minimum. Administrative PRs (source-update etc.) must fill in all required
sections. The image rights and the agreement to the data contribution policy
are given when a proposal is sent, not here. The full machine contract is at
https://github.com/4dcitygml/tools/blob/main/docs/exchange-contract.md
-->

## PR type
<!-- Pick exactly one. Types whose dedicated CI is not implemented yet must not be marked Ready for review. -->
- [ ] `correction` (everyday attribute / geometry / position / texture fixes)
- [ ] `lifecycle` (rebuild, split, merge)
- [ ] `identity-correction` (fixing a mis-linked ID in published history)
- [ ] `source-update` (applying an official source / annual edition)
- [ ] `semantic-correction` (supported pilot recipe only; requires its released tools version and evidence)
- [ ] `schema-update` (adding edition-specific artifacts and validation profiles)
- [ ] `carry-forward` (re-basing the repository's changes onto a new official edition)
- [ ] `schema-migration` (registry-driven re-serialization into a new edition when the repository is the master copy)
- [ ] `layout` (semantics-preserving mesh subdivision)
- [ ] `texture-gc`
- [ ] `revert`
- [ ] documentation / configuration only (code is not accepted here — propose tools in `4dcitygml/tools`)

## Target buildings / scope
<!-- The stable building ID (as `building_id` in 4dcitygml.json names it) of each affected building. Bulk submissions (with a provenance manifest): one ID per commit. Administrative PRs: specify the mesh or manifest. -->
-

## Summary of changes <!--sec:reason-->
<!-- Required — CI marks the PR as "reason missing" if this section is empty. What was changed and why (position fix / height correction / texture replacement etc.), plus the supporting evidence (official source, on-site photo, ...), in 1-2 lines. -->


## Related issues
<!-- Fixes if the change closes it, Refs if merely related. "None" if none. -->


## Additional notes (optional)
<!-- Supporting documents, sources for the correct values, points you want reviewers to look at. -->
