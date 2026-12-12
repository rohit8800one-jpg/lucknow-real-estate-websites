# QA report — Maya Real Estate (Prop.B.C.Pant) · S03 Newlyweds' First Key (Phase 3, worker B11)

Client: Maya Real Estate (Prop.B.C.Pant), Lucknow, Uttar Pradesh · phone +91 98391 71979 ·
story S03, cast hindi_belt, style soft_morning_pastel, headline H5, accent #D9A7A0.
Built 2026-12-10. No push (coordinator pushes). Shared group S03-hindi_belt-soft_morning_pastel-g3 (s3–s6 reused); s1–s2 unique to this client.

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, and on the nameboard.** Headline
  "Step Into Your Future / with Maya Real Estate (Prop.B.C.Pant)", loader-name wordmark unchanged, loader-sub
  "NEWLYWEDS' FIRST KEY". Nameboard: named (31px dark, lines=['Maya Real', 'Estate', '(Prop.B.C.Pant)']).
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path for
  this client, so the site uses its text wordmark. No logo was invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe was possible
  from this build (no browser in this subagent); still-image review of the 5
  composited scenes only — see "Seam verdict" below. The coordinator's live
  desktop + mobile scroll check is still required before this counts as passed.
- [~] **PARTIAL — Same family recognisable, with AI variation.** s1–s2 generated
  from a per-client character sheet derived from the shared group's sheet; the
  shared s3–s6 family matches the group sheet. Faces vary slightly scene to
  scene, as in every sample — same people, not identical renders.
  Hands and faces clean in all used images; no extra fingers or distorted hands
  visible. Children only in wholesome everyday settings, fully clothed.
- [x] **PASS — No stray AI text.** No legible text, logos or watermarks anywhere.
  Nameboard (s6) carries only the composited client name. Any faint marks are
  illegible at site size.
- [x] **PASS — Ritual neutral.** Ritual neutral — lit lamp / sweets / warm welcome only; no religious iconography (none specified).
- [x] **PASS — No returns/appreciation claims anywhere** (no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel and wa.me links present in the call card, visit card, footer and
  SITE_CONFIG (wa/tel 919839171979, displayPhone +91 98391 71979).
- [x] **PASS — Hero weight within target.** 359 KB total
  (s1–s6 all ≤150 KB); 6 × 1024×1024 webp; `node --check story-ring.js` OK. All 5 PIL
  composites pixel-diff 0 in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies); engine keeps the no-WebGL fallback (scene 1 still) and
  reduced-motion handling from the base build.

## Seam verdict (honest) — still-image review only, no live render

Still-image review of comp1..comp6: portal objects centred in s1/s2; shared-group comps carry their logged defects (see group.json). Live scroll probe not possible from this build; coordinator to verify.

## Defects / notes

- s4: ribbon key and both hands cross the paste bottom edge; composite paste would slice the key/hands
- s3 (fixup v2): pointing fingertips enter the central 50% paste zone (left fingertip ~40%, right ~60% width); composite paste would slice fingertips — same minor pattern as accepted s3s in other groups

## Images

Generated 3 total, used 3. Wasted 0:
- None.

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept). All five references resolve.
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #D9A7A0), story (S03 / hindi_belt / soft_morning_pastel) and 6
  scenes added. Parses cleanly.
- Hero initial text = chapter 1 (Step Into Your Future / with Maya Real Estate (Prop.B.C.Pant) / Scroll to begin your story.);
  Next card = scene 2 (The Loan Desk / Holding hands, planning ahead); loader-sub = NEWLYWEDS' FIRST KEY.
- Section order now listings → insights → contact → about (verified by id
  order).
- No "Demo Homes" text anywhere; no RERA; no prices. Demo-listings
  wording kept as-is per the standing listings rule.
- Shared files untouched: story-engine.js / story-style.css md5-identical to the
  dive-story-samples copies.
