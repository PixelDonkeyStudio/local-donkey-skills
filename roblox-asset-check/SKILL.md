---
name: roblox-asset-check
description: Preflight Roblox Creator Store assets — thumbnails, icons, UI kits, and Luau scripts — for size, readability, safety, and moderation triggers before upload. Use before publishing or updating any Roblox template, UI kit, plugin, or game asset.
license: MIT
---

# Roblox asset check

Most Roblox rejections and dead listings are preventable: wrong image size,
unreadable thumbnail at small scale, trigger words in copy, third-party
asset IDs in scripts, or a price change that never reached the cover.
Check all of it before upload, in one pass.

## 1. Images

- [ ] **Thumbnail**: 1920×1080, subject readable at phone size — shrink it
      to ~10% and confirm the game type and one focal element still read
- [ ] **Icon**: 512×512, safe inside the circular crop; nothing important
      in the corners
- [ ] No borrowed IP, logos, or characters you cannot license
- [ ] Text on image: ≤ 4 words, high contrast, no fine print
- [ ] Cover price/name matches the listing price/name *today*; after any
      price change, regenerate covers and upload under new filenames
      (clients cache by path and will show the old cover)

## 2. Luau scripts

- [ ] No hardcoded third-party asset IDs (sounds, decals, meshes) — they
      break, get moderated, or belong to someone else
- [ ] Scan for dangerous patterns: `loadstring`, `require(<numeric id>)`,
      `HttpService` calls to unknown endpoints, obfuscated strings,
      `getfenv` tricks. A template should be readable by its buyer.
- [ ] RemoteEvents/RemoteFunctions validate on the server; never trust
      client-sent amounts, positions, or ownership
- [ ] No banned-function names or trigger words anywhere — code, comments,
      variable names, listing title, tags, description. Scrub before
      upload, not after a moderation strike.
- [ ] Works dropped into a fresh place: scripts in the documented service
      (ServerScriptService etc.), enable, play — no manual surgery

## 3. UI kits

- [ ] Scales on phone, tablet, desktop (test at 3 aspect ratios; use
      UIAspectRatioConstraint / scale-based sizing, not fixed offsets)
- [ ] Touch targets ≥ 44 px equivalent; text legible at smallest size
- [ ] Free/sample version shows the studio name and the paid product
      in-world, with no raw off-platform URLs in-game

## 4. Listing

- [ ] Title says what it is + genre keyword a buyer searches
- [ ] Description: features as verifiable claims only — every claim is
      something QA actually ran
- [ ] Price at market floor for a new studio; raise after reviews, not before
- [ ] Screenshots show the real product in a real place, not mockups
- [ ] Appeal readiness: keep source files and license notes; if moderated,
      appeal once with evidence instead of re-uploading variants

## 5. Post-upload verification

- [ ] Open the live listing logged-out; confirm images, price, and
      description are the new versions (cache lies)
- [ ] Download/install your own asset into a test place and play it
- [ ] Log listing URL, price, and date in your product ledger

## Gate

Do not upload with any box unchecked. A rejected asset costs more time
than the ten minutes this pass takes, and repeated strikes cost the account.
