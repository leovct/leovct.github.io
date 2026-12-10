# leovct.github.io

Source of Léo's personal blog, built with Hugo.

## Architecture decisions

Léo is the decision owner of this repo. Agents write each structural decision as an ADR in `docs/adr/` (see its README), Léo validates it before any code, and a conforming implementation then needs no review from him.

- Triggers, a closed list: a schema or migration, auth and permissions, cache, a new dependency or service, a module's split or interface, an API contract change. Everything else (bumps, fixes, docs, UI tweaks) skips the ADR.
- Circuit: write the ADR in status `Proposed`, committed alone, with no code. An agent reviewer (a review subagent outside a team) challenges its alternatives, risks and consistency with the accepted ADRs until it approves. The ticket then waits for Léo with the reason `review : adr léo`, assigned to him. Once he accepts, set the ADR to `Accepted`, implement, cite the ADR in the commits, and have the reviewer check the code follows it.
- Done: once everything is verified, the implementation matches the accepted ADR and all checks pass (reviewer approval included), the agent marks the task done (`bl done <ref> --demande`); Léo does not check behind. If the decision does not hold during implementation, update the ADR and send it back to review: never deviate silently.
