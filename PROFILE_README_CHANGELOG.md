# Profile README refresh — 2026-12-03

## Files changed

- `README.md` — refreshed the profile narrative and information hierarchy.
- `assets/profile-hero.svg` — added a custom, repository-hosted monochrome vector hero (1200 × 340).
- `PROFILE_README_CHANGELOG.md` — this record of changes and rationale.

## README changes

1. Replaced the animated Capsule Render header and typing widget with a custom SVG hero. This creates a stable, self-owned visual asset without a third-party image-rendering dependency.
2. Tightened the headline/summary around security engineering, security tooling, network security, and offensive security. It avoids presenting the profile as three disconnected specialties.
3. Added internship/junior opportunity intent while retaining student status and avoiding claims of professional employment.
4. Reordered featured work around NexusSIEM and Atom-Hardening, followed by DaemonHID and the basic scanner.
5. Rewrote project descriptions to be concise and technically bounded. DaemonHID's optional peripherals are explicitly marked as awaiting physical validation; Atom is described as an auditing tool rather than an auto-remediation product.
6. Added a labs/research section and concrete current learning direction.
7. Preserved the existing external links, monochrome aesthetic, skill icons, and GitHub activity widgets.
8. Removed the typing animation and decorative footer wave to reduce visual noise and dependence on dynamic embeds.
9. Consolidated training and added the Fidélitas 12-hour AI microcredential. Learning paths/courses are explicitly distinguished from proctored professional certifications.
10. Removed the separate streak widget, keeping the main account/language cards and contribution visualization.

## Editorial principles

- No invented production-scale metrics, CVE claims, accepted upstream PR counts, or certifications.
- Distinguish implemented, compiled, physically validated, and experimental functionality.
- Favor evidence in project repositories over decorative GitHub statistics.
- Keep the profile README as a concise landing page; deeper implementation details belong in each project's documentation.

## Suggested follow-up (not performed in this change)

- Add screenshots and architecture diagrams to NexusSIEM and Atom-Hardening READMEs.
- Publish one reproducible lab writeup with scope, commands/evidence, findings, remediation, and limitations.
- Make a first small, meaningful upstream contribution and link the merged PR only after it is accepted.
