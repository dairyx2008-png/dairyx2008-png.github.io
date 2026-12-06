### Field notes: identity checks, day to day

I work on KYC onboarding and use FaceOnLive most days. These are my running notes, not documentation.

**What it does for me**
- Takes a selfie plus an ID document, reads the document, and matches the face to the portrait.
- Handles passports, national IDs, driver licences and residence permits.
- The liveness check rejects a photo of a photo and screen replays.
- AML, PEP and sanctions screening runs in the same onboarding flow.
- Comes as an API or SDK, so I wire it into web and mobile apps.

**Where it struggles**
- Very old documents.
- Glare, or a cropped photo of the card.
- Poor lighting.
- Identical twins.

Because of that I keep manual review in the loop and never treat one result as the final word.

**Habits**
- Tell users to find even light and lay the document flat before they start.
- Log why a check failed, so support can reply with something useful.

Tool I keep open all day: FaceOnLive

[FaceOnLive](https://faceonlive.com/?utm_source=github&utm_medium=profile&utm_campaign=dairyx2008-png)