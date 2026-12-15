# MUSE researcher review

## Current review build
- Build ID: `abbc757df6b4fe087f72`
- Revision: First-person message wording, four comprehension questions, one practice and three evaluation recordings.
- Local validation: syntax, simulated response storage and allocation, and synthetic-video browser checks passed according to the private build's validation report.
- Live Apps Script deployment and actual-video checks: not verified. The public landing page remains closed to recruitment.

[One-page consent form for researcher review](MUSE_Consent_Review_v5_2.pdf)

Institutional approval and the unresolved payment, data access/retention/sharing and withdrawal/ethics contact terms must be finalized before participant use.

## Deployment
Replace the Apps Script server code using the matching private FirstPerson package, save it, and deploy a new version. Verify the intended build and the end-to-end study flow before restoring participant access. Updating this GitHub repository does not deploy Apps Script.

The private study bundle, answer data, assignment data, transcripts, message tables and server code are not distributed through this public repository.

## Public entry page

The public landing page is prepared for the current study. For internal testing of the normal participant interface, use [the test entry page](https://amychun-honda.github.io/muse-human-evaluation-public/?test=1) only after deploying the matching Apps Script in preview mode. Test entry does not forward Prolific identifiers. It is not an access-control boundary; do not distribute it as a participant invitation.

The landing page has a `RECRUITMENT_OPEN` switch that is currently false. After institutional approval, final build readiness and live end-to-end verification, set it to true and use the normal Pages URL in the approved Prolific study, with the three invitation parameters. The server's own eligibility, consent and readiness checks must remain enabled. GitHub Pages does not deploy Apps Script.
