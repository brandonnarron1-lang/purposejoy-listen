# The Next Step — PurposeJoy release handoff

**Continuity and evidence only. This directory is not a deployment of this repository.** GitHub `main` is the historical React/Vite PWA and is not the live static player's origin. Do not deploy or merge the old app as a way to publish this release.

Release record: **2026-12-23 · v1**. Public credit: **With Mike Eatmon · PurposeJoy**. Disclosure: **AI-assisted music and vocals**.

## What shipped

- [Release page](https://purposejoy.org/releases/the-next-step/): the four-minute cinematic film and four portrait excerpts.
- [Song in PurposeJoy Listen web](https://player.purposejoy.org/song/the-next-step/): original 240-second recording, artwork and 48 reviewed lyric cues.
- Verified media: cinematic film, four Shorts/Reels, 320 kbps MP3, 256 kbps AAC and two artwork assets. Exact permanent URLs, byte sizes and SHA-256 hashes are in `PUBLIC_MEDIA.json`.
- Six final video exports passed source-audio comparison; the iPhone sharing copy is retained in the delivery kit. All 18 sampled audio windows showed zero lag and all six exports showed zero drift. See `AUDIO_QA_SUMMARY.json`.

The web catalog now has 21 tracks and 19 music videos; all earlier track/video IDs were preserved. YouTube and native social posts remain unsubmitted, and native iOS delivery remains unverified. See `PUBLICATION_STATUS.md` and the four-job `PUBLIC_SOCIAL_QUEUE.json`.

## Live architecture and rollback evidence

The release uses the `purposejoy-next-step-release` Cloudflare Worker overlay over the inspected existing site/player. The prior static player remains on `purposejoy-player-v4`; the historical GitHub app was not deployed. `WEB_DEPLOYMENT_RECEIPT.json` records the actual Worker version, route IDs, player DNS proxy change and exact rollback operations. `WEB_RELEASE_ROLLBACK.md` contains the recorded rollback and eventual source-integration procedure. `LIVE_WEB_VERIFICATION.json` records the successful public checks.

The receipt's rollback operations remove only the two release routes and restore the recorded player DNS proxy flag. Apply them only after reconciling the then-current deployment. This documentation does not execute a rollback, change DNS, install a workflow or deploy application code.

The temporary transfer Worker/Workflow and 117 staging chunks were removed after all nine instances became terminal. Final media, artwork and the production overlay were preserved. See `TEMPORARY_TRANSFER_CLEANUP_SUMMARY.json`.

## Continue in the existing systems

`Native_iOS_Continuation.md` identifies the documented Mac source paths and the evidence still needed for the installed app. Keep the live static source, modernization repository and native app source distinct. The full delivered production kit retains the locked edit, captions, original recording, fonts/licenses, production code and detailed receipts.

This handoff adds text and JSON under this versioned release directory only. It includes no credentials, signed transfer URLs, media binaries, app-code changes or deployment workflows. Keep the associated pull request in draft until its continuity record is reviewed; no merge or deployment is part of this handoff.
