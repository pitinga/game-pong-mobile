# Project context — game-pong-mobile

Godot 4.7.2 / GDScript Android Pong, one Free/PRO app; classic, survival and local multiplayer with established touch controls and entitlement rules.

Read README, project.godot, existing tests and workflows before changes. Canonical [individual roadmap](https://github.com/pitinga/pitinga-development/blob/main/docs/MOBILE-GAMES-ROADMAP.md); follow the corresponding MGS task, preserve private planning and verify actual HEAD and CI.

Keep existing purchase ID, verification and ads gates, Android export identity and Free/PRO behavior. Existing CI prohibits public build artifacts and production signing; existing public store captures are now maintained under docs/screenshots.

Actual screenshots: docs/screenshots/ with source provenance, separate from device QA. Manual AI Project Review dispatches a private review in game-mobile-builds using PRIVATE_REVIEW_DISPATCH_TOKEN or by direct private workflow launch. Do not publish Android artifacts or modify signing/monetization without explicit authorization.

## Handoff — first Copilot review (2026-12-07 UTC)

First static and visual review completed; [private report](https://github.com/pitinga/game-mobile-builds/blob/main/docs/ai-reviews/game-pong-mobile/latest.md). Findings are candidates for validation, not runtime reproduction or release approval. Keep detailed security findings and reports private. P0 remains the latest stable Godot baseline (currently 4.7.2), including engine, export templates and CI.

- P0: validate entitlement integrity before commercial activation; keep sensitive implementation details in the private review. Verify Android 7+ ARM64 physical QA and private build provenance.
- P1: investigate the hypothetical stale Billing callback race with mock sequences; preserve existing purchase IDs and Free/PRO boundaries.
- P2: improve legibility of disabled purchase/restore controls.

Before implementation: map the work to the existing private MGS backlog, reproduce findings, preserve product contracts, add regression evidence and refresh affected screenshots. Do not activate monetization or publish builds. Follow-up review only after tested changes; physical Android QA remains a separate gate. No issue acceptance is implied.
