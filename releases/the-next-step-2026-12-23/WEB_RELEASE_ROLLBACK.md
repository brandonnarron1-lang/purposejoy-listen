# The Next Step — release overlay rollback

This release uses the existing PurposeJoy origins with a separate, reversible Worker overlay. No previous Pages asset manifest, landing Worker version, catalog source, database row, or media object was overwritten.

## Live resources added

- Overlay Worker: `purposejoy-next-step-release`.
- Account: `387ef9c6271adc9d99dae6dd2791dc4a`.
- Zone: `92e8b3cf8ab677538204497ab972e8ab`.
- Player route: `player.purposejoy.org/*`, ID `8286dd9191704d1e8f426d18ad88f504`.
- Site route: `purposejoy.org/*`, ID `c8e29eb918f9467a976f6698511eba20`.
- Existing more-specific `/events/*`, `/go/*`, and `/from/*` routes remain attached to `purposejoy-social-links`.

Cloudflare route patterns must end in `*` to match query strings. The Worker itself has an explicit path allowlist: catalog, lyrics, presentation/service-worker scripts, the two new artwork paths, the verified player page transforms, the homepage, and the new release page. Every other path and every non-GET/HEAD request passes to the existing origin unchanged.

## Exact rollback

Use the existing authenticated Cloudflare connector. Do not create or expose a new API token.

1. DELETE `/zones/92e8b3cf8ab677538204497ab972e8ab/workers/routes/8286dd9191704d1e8f426d18ad88f504`.
2. DELETE `/zones/92e8b3cf8ab677538204497ab972e8ab/workers/routes/c8e29eb918f9467a976f6698511eba20`.
3. PATCH `/zones/92e8b3cf8ab677538204497ab972e8ab/dns_records/de062622a2c040f342262bdd4f06921a` with JSON `{"proxied":false}`.

Step 3 restores the previous proxy-only setting. The existing CNAME target is `purposejoy-player-v4.pages.dev`; its name, type, target, TTL, settings, and tags were preserved. Before/after records are in `Player_DNS_Before.json` and `Player_DNS_After.json`.

After rollback, check the original homepage, player, Apple association, and social redirects. The original active Pages deployment is `43aed8aa-2749-41b6-8b6e-1511ead24257`. The original landing Worker version at publication is `7844950e-47d0-4be9-8d10-0cbc7ce3f1c6`; neither was replaced.

Do not delete released R2 media as part of a routing rollback. Their immutable, checksum-addressed URLs may already have been shared. The overlay Worker can remain unattached for review; delete it only after confirming no route still uses it.

## Codex merge and retirement

Source files are `release_overlay_worker.mjs`, `build_release_overlay.py`, `build_release_page.py`, and `prepare_release_catalog.py`. Generated assets and exact data changes are in `web_release_overlay/`.

Merge the new release into the current static-source checkout identified by the team's current Codex handoff, not the older GitHub main snapshot. Preserve the complete current site/player assets, `_headers`, `_redirects`, Apple association, all existing catalog entries, lyrics, and current social routes. Integrate the direct-video record without a fabricated YouTube ID; the new stream URL is allowlisted to its exact release checksum. Keep the four Shorts on the dedicated release page rather than adding an unsupported Shorts collection to the old catalog.

The overlay checks baseline catalog/lyric content and baseline script hashes before replacement. It passes through changed origin assets instead of masking a future Codex update. Homepage replacement also checks the recovered origin hash; unknown responses pass through intact. If an origin update causes the release feature to disappear, reconcile the new origin deliberately, rebuild, preview, and deploy. Do not weaken the guards.

Once the current source deployment contains the release, remove the two overlay routes. Keep the proxy setting if the merged infrastructure requires it; the exact previous value is recorded for a full rollback.

## Scope and receipts

- Website and web player publication is verified separately from native iOS distribution.
- No YouTube ID or native social-post receipt was invented.
- Native iOS source/update ingestion was not verified.
- All published film and Short files passed full native streaming SHA256 checks plus public HTTP range checks.
- Temporary multipart chunks and the private assembler are separate from the live overlay. Cleanup is complete: 117 staging objects, the temporary Workflow, and its private Worker were removed. Evidence is in `Temporary_Transfer_Cleanup.json`; final media and the production overlay remain.


Implementation filenames and detailed before/after snapshots above refer to the delivered production kit. This continuity directory includes the deployment receipt and does not include or execute application/deployment code.
