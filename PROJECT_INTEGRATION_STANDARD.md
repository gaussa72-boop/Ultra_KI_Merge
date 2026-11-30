# Project Integration Standard

This repository is the central project catalogue and shared integration cockpit for the user's connected projects.

## Required workflow for every new project
1. Keep the project's own GitHub repository and deployment as the source of truth. Do not copy or merge production code blindly into this hub.
2. Add every newly created or connected repository to `unified-app/index.html` in the `projects` catalogue.
3. Assign a clear category, owner, default branch and verified GitHub URL.
4. Add Render service URLs and dashboard links only after they have been returned by the connected Render account. Never invent service URLs or claim that a service is healthy merely because it exists.
5. The existing project cards, search, app/repository views and website-agent context selector must continue to work for the new entry.
6. Match the AUREALIS OMNIA visual system: responsive dark cosmic interface, gold/cyan accents, readable cards, clear labels and accessible controls. Preserve each project's own brand and special design when linking to its independent site.
7. Preserve each project's unique features, AI persona, data model, domains, integrations and deployment. Do not overwrite or delete existing production systems.
8. Keep logically separate projects separate even when they are listed in the same central cockpit. In particular, keep the Lyca/Parfum/Sneaker/Drop-shipping group and the Rothshild project in their designated repositories and preserve their data and integrations.
9. Update the repository count and this README when the catalogue changes.
10. Verify the resulting catalogue entry and repository commit before reporting completion. Report deployment as complete only after a deployment status or live check confirms it.

## Current integration boundary
The central cockpit is a registry and navigation/integration layer. A catalogue entry does not mean that source code has been physically merged, that an autonomous agent is running, or that a deployment is healthy. State these distinctions clearly.
