# MUSE researcher review

## Release integration
- Private review build: `3952fed14ba4cddeec67` — five-condition, 50-participant balanced allocation; adjustable practice speed, fixed main-recording speed, full-viewport default, varied attention pop-ups, retained final frame and chat, in-page questions, loading indicators, and expanded instructions.
- This is a **researcher review build**. Collection-matched 12 × 8 recordings, actual-video checks, the practice source check, and approved consent are pending. Recruitment must remain closed until a verified release is deployed.
- The public entry checks the matching backend build before forwarding a complete Prolific invitation. A direct visit opens the Apps Script interface. The new interface appears after the researcher redeploys the matching private server code.
- Local simulated enrollment, response storage, and synthetic-video UI tests passed. Live Apps Script, Google Sheets, game media and human timing have not been verified.

[Updated one-page consent form for researcher review](MUSE_Consent_Review_50.pdf)

This is a review draft, not approved participant consent. Finalize ethics approval, consent terms and the actual-video end-to-end checks before recruitment.

## Entry URLs
- [Participant entry](https://amychun-honda.github.io/muse-human-evaluation-public/)
- Direct visits, including the old `?test=1` link, open the ordinary evaluation interface. Apps Script controls preview and main enrollment.

The private release contains deployment and verification instructions. GitHub Pages does not deploy Apps Script or publish the Prolific study. Do not publish the private study bundle, transcripts, answers, assignments, message tables or server code here.
