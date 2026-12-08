# LinkedIn access — how it works

How LinkedIn is reached for this work, and how the sign-in is checked before anything else happens.
Written from the working record: verified live 2026-11-12, 2026-11-27, and 2026-11-29.

## The route

- The working route is the Muse cloud browser (Environment 1).
- It holds a signed-in LinkedIn session as Casey Barton.
- Profile: https://www.linkedin.com/in/caseybartonai/
- The session persists across tasks on the shared default profile.
- The device/phone browser is not signed into LinkedIn and holds no saved LinkedIn login. Do not route LinkedIn work there.
- There is no LinkedIn password in the Secure Vault, and the agent never enters LinkedIn credentials.
- If the session is live, there is no sign-in step at all.

## Verify the sign-in, every time

1. At the start of every LinkedIn task, open the user's own profile page in the cloud browser.
2. Read the signed-in state from that page.
3. Include this verification step in every browser brief for LinkedIn work. A step that exists gets included every time.

## Failure modes

- Browser sign-in state is temporary. A reported sign-in wall is a first reading, never settled state.
- Retest on the cloud browser before reporting LinkedIn unreachable.
- The failure this rule exists for: on 2026-11-12 a first attempt reported a sign-in wall and it was treated as settled. The playbook step — open LinkedIn in the same browser and copy the profile URL from the user's own profile — existed since 2026-11-06 and had been left out of the brief.

## Known limits

- Some InMail threads will not load in the session. Shivani Singh's thread (November 2026) did not load; the fallback was email.
- A profile's message button can sit behind a Premium wall.
- Service-marketplace pages blur names behind Premium.
- Premium-gated requests show no budget.

## What the route has carried

- Reading the inbox and InMail.
- Sending message replies: Peauka Dey and Teju K, 2026-11-29.
- Reading connection messages: Jude Umeh.
- Checking service-marketplace consulting requests: 2026-11-27.
- Supplying the profile URL to job applications.
