# MUSE researcher review

## Release integration
- Private release build: `ba10d9f97fb65b5fe513` (latest concise communication revision, four comprehension questions, one practice recording and three evaluation recordings).
- The public entry now queries a read-only status response from the matching Apps Script release. No participant identifiers are sent in that request.
- A direct visit without Prolific identifiers now immediately opens the ordinary Apps Script evaluation interface. Complete Prolific invitations are forwarded only when the backend reports the main study is open. There is no second GitHub opening switch.
- The backend launch helper is editor-only. Local validation of the release logic and simulated enrollment passed; live deployment and approval are not verified.

[One-page consent form for researcher review](MUSE_Consent_Review_v5_2.pdf)

The consent review form is not the approved participant document. Finalize institutional approval, the consent terms and the actual-video and end-to-end checks before recruitment.

## Entry URLs
- [Participant entry](https://amychun-honda.github.io/muse-human-evaluation-public/)
- Direct visits to the participant entry (including the old `?test=1` link) open the ordinary evaluation interface. Apps Script controls preview versus main enrollment. A preview does not count as a Prolific submission.

The private release package contains deployment instructions, the launch-check and launch helpers, and the verification scripts. Deploy its server code to the existing Apps Script deployment. GitHub Pages does not deploy Apps Script or publish the Prolific study.

The private study bundle, answer data, assignment data, transcripts, message tables and server code are not distributed through this public repository.
