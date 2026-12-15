# MUSE researcher review

## Release integration
- Private release build: `7a03f7e6cbfb482fb3df` (first-person messages, four comprehension questions, one practice recording and three evaluation recordings).
- The public entry now queries a read-only status response from the matching Apps Script release. No participant identifiers are sent in that request.
- The participant link is shown only when the backend reports that the main study is open and a complete Prolific invitation is supplied. There is no second GitHub opening switch.
- The backend launch helper is editor-only. Local validation of the release logic and simulated enrollment passed; live deployment and approval are not verified.

[One-page consent form for researcher review](MUSE_Consent_Review_v5_2.pdf)

The consent review form is not the approved participant document. Finalize institutional approval, the consent terms and the actual-video and end-to-end checks before recruitment.

## Entry URLs
- [Participant entry](https://amychun-honda.github.io/muse-human-evaluation-public/)
- [Normal interface test](https://amychun-honda.github.io/muse-human-evaluation-public/?test=1) (matching preview deployment required)

The private release package contains deployment instructions, the launch-check and launch helpers, and the verification scripts. Deploy its server code to the existing Apps Script deployment. GitHub Pages does not deploy Apps Script or publish the Prolific study.

The private study bundle, answer data, assignment data, transcripts, message tables and server code are not distributed through this public repository.
