# Finding and vetting a third-party API or library

Most Light tools wrap someone else's data or content (Audible, Spotify, a calendar). Whether
the tool is possible usually depends on that API or library, so this runs before design.

## 1. Discover candidates

Search in this order, and record every source:

1. The service's official developer docs and API terms (e.g. developer.spotify.com).
2. GitHub: `<service> api`, `<service> client`, `<service> cli`; sort by recent activity.
3. Package registries for the languages you could use: Maven Central (on-phone Kotlin),
   PyPI and npm (a companion server).
4. Projects that already solved a similar problem for another constrained device (e-ink readers,
   car head units, self-hosted players). Their READMEs often list what broke.
5. Forums and issue trackers for recent breakage (`<library> 401`, `<library> captcha`, `deprecated`).

Shortlist 2–4 candidates, official and community-built, including ones that cover only part of
the feature. If nothing fits, the answer is "not feasible yet". Write that up with the evidence.

## 2. Score each candidate

| Question | What to look for |
|---|---|
| **Sign-in** | OAuth with PKCE, device code flow, or reverse-engineered login? Captcha/2FA? Token refresh built in? Where would credentials live (phone DataStore vs encrypted on a server)? The phone can't open a browser or receive a redirect, so OAuth needs a computer browser plus a server (or a device-code flow). Does the API need a registered developer app or a paid/premium account? |
| **Coverage** | Does it do everything the feature needs: library/catalog, metadata, search, chapters or tracks, playback or download, position or state? List each need and mark it. |
| **Content and DRM** | Can the content actually play on the phone, legally and technically? Raw audio URL, a DRM'd file needing conversion, or remote control of playback elsewhere? This question decides most projects. |
| **Two-way sync** | Can it read **and** write state (position, likes, progress)? Timestamp format and timezone (Audible's timezone-less timestamps were UTC). Conflict behaviour. |
| **Health** | Official or reverse-engineered? Last release, open issues, maintainers, tests, docs. Reverse-engineered APIs can break without warning; plan a fallback. |
| **Terms and limits** | What do the API terms allow (personal use, non-commercial, no other clients)? Rate limits, quotas, required app review or premium accounts. Light may reject a tool on third-party terms. |
| **Where it runs** | Is it a Kotlin/JVM library on the SDK allow-list, or a plain HTTP API callable with OkHttp/Ktor? If it's Python/JS only or needs secrets or heavy processing, it needs a companion server. |

Mark unknowns as open questions, not guesses.

## 3. Test the deciding questions

Reading docs can't confirm some things, like whether sign-in works with the user's account or
whether a stream URL plays in media3. For any question that decides feasibility, run a short,
throwaway test (a script against the API, or a single-screen tool) before committing.

## 4. Write it up

Save `docs/research/<date>-<service>.md` in the new project:

- The feature's needs.
- Each candidate: link, scores against the table, open questions.
- Test results.
- Recommendation, and the architecture it implies (on-phone only vs companion server).

Then brainstorm and spec on top of that decision.

## Worked example: light-audible (Nov 2026)

- Candidate: the `audible` Python library (powers audible-cli). Reverse-engineered, actively
  maintained.
- Sign-in: external browser login with captcha/2FA, device registration, auto token refresh.
  It can't run on the phone, so a server does it and the user pastes the redirect URL into a
  setup page.
- Content: AAXC files with a per-book key and IV. The server decrypts and remuxes them with
  `ffmpeg` to `.m4b` (moov at the front so range requests seek), stores them in a bucket, and
  the phone streams presigned URLs. Some titles (podcasts, newer formats) have no AAXC and are
  marked unplayable.
- Sync: reads and writes last position heard; timestamps had no timezone and were UTC.
- Result: Python-only and needs secrets and conversion, so it uses a companion server.
