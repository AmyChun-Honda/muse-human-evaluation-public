# MUSE / HUMRAC researcher review

## Current release
- Private Apps Script build: `51e60b057144c1284e7d`. Five-condition study, 50 balanced participant slots, one practice and three evaluation recordings per participant.
- The 18 participant-facing 12 × 8 review recordings are stored in `videos/`. See [media manifest](media_manifest_12x8.json). The corrected recording is included. Some videos were re-encoded for efficient web delivery while preserving resolution, frame count, duration and all frame presentation timestamps.
- The matching private server release contains the revised communication messages and interface. Local browser playback and chat-seek checks with the delivery media passed.
- **Researcher review only:** the exact collection camera rule, source-state reconciliation, candidate-pool equivalence, live deployment checks and institutional approval are pending. The matching backend blocks main recruitment.
- The public entry checks the matching backend build before forwarding Prolific invitations. Direct visits open the Apps Script interface. Redeploy the matching private server code to update that interface.

[Consent form for researcher review](MUSE_Consent_Review_50.pdf)

This is a review draft, not approved participant consent.

## Entry
[Evaluation site](https://amychun-honda.github.io/muse-human-evaluation-public/)

Private server code, answer keys, assignments, raw logs, and condition-message tables are not distributed in this public repository. GitHub Pages does not deploy Apps Script or launch Prolific. Existing legacy media are retained.
