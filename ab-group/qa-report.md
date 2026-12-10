# QA report — AB Group · S06 The NRI Returns (pilot, 2026-12-10)

- Client: **AB Group** (slug `ab-group`), Lucknow, Uttar Pradesh · mixed · phone +91 96956 99931
- Story S06 · cast hindi_belt · style golden_hour_cinematic (accent #C9A35C) · headline H2 ("Your Story Begins / with AB Group")
- Method: v2 mechanical backwards rebuild (S05-v2 method). s6 anchor kept as-is; s1–s5 regenerated once each; PIL paste, pixel-diff 0 in the inner paste region for all 5 composites.
- Images: **generated 11, used 6, wasted 5** (v1 s1–s5, superseded by the v2 regens; kept in `~/workspace/dive-story-rollout/pilot/ab-group/raw/s1-v1.webp` … `s5-v1.webp`).
- Hero weight: **650 KB total** (s1 99.9 KB, s2 94.1 KB, s3 89.4 KB, s4 143.4 KB, s5 109.8 KB, s6 113.4 KB — all ≤150 KB, all 1024×1024 webp); story-ring.js 887,864 bytes. `node --check story-ring.js` passes.

## Playbook §10 QA gate (honest)

- [ ] **Client name spelled exactly as `AB Group` in headline, loader, and on the nameboard** — PARTIAL. Headline "with AB Group" and loader "AB GROUP" are exact. The nameboard in s6 is **blank** (no name/logo composited onto it — nameboard compositing was not part of this pilot task; images were generated blank per the brief). Needs a compositing step if the nameboard must carry the name.
- [x] **Real logo composited (or `NEEDS_LOGO` logged)** — `NEEDS_LOGO`: no `logo_path` in clients.csv for ab-group; the site uses its pre-existing text wordmark "AB GROUP" (unchanged). No logo was invented or composited.
- [x] **Seam test: no visible rectangle, jump or colour pop** — PASS by construction: pixel-diff 0 for all 5 composites, and all 6 composited images were viewed — no rectangle is visible at any paste boundary (comp2/comp3/comp4/comp5 read as the next scene sitting inside the portal). Not yet verified in a live browser render (no browser in this subagent) — the coordinator's render probe is still needed. See the scene-1 caveat under the next box: that is a portal/face-placement defect, not a seam rectangle.
- [ ] **Same person recognisable across scenes; hands and faces clean** — FAIL (scene 1; minor issue scene 4). The family is recognisable across all 6 scenes (same green-shirt NRI, yellow-saree mother, grey-haired father, two children; no distorted hands, no extra fingers). BUT in **comp1** the nested scene covers the wife's face (only hair/sliver visible) and the father's face (only grey hair visible above the nested image) — both s1 attempts rendered the phone portal at ~16% width instead of the central 50%, so the 50% nested image overflows it. The one-regen-per-scene limit was used for s1; v2 was kept because it keeps the NRI protagonist fully visible (v1 hid the NRI's and mother's faces too). In **comp4** the NRI's profile face is half-sliced at the nested image's right edge (he stands at the far right edge of s5). comp2, comp3, comp5, comp6 are clean.
- [x] **No stray AI text anywhere in the images** — PASS. No legible text, logos or watermarks. Desk papers carry illegible scribbles, the s6 plan board has architectural linework only, background shop/airport signs are blurred and illegible.
- [x] **Ritual/iconography matches `ritual`** — PASS. Ritual neutral; no religious iconography anywhere.
- [x] **No returns/appreciation claims anywhere** — PASS (n/a for S06; none present).
- [x] **Footer disclaimer present; RERA shown only if provided** — PASS. Footer now reads "Demo listings — real properties replace them after the owner shares them. Visuals are representative." No RERA number anywhere (none provided). No prices anywhere.
- [x] **Call and WhatsApp buttons work with the right number** — PASS in markup (verified: `tel:+919695699931` and `wa.me/919695699931` throughout, incl. call card, float button, contact section, footer, SITE_CONFIG). Live click-test not done — no browser in this subagent.
- [x] **Hero asset weight within target** — PASS. 650 KB total ≤ 1.2 MB; every scene ≤150 KB.
- [ ] **Reduced-motion and no-WebGL fallbacks work** — NOT VERIFIED. The fallback markup (`hero-fallback` img, canvas) and engine code are inherited unchanged from the shared story-engine.js / story-style.css, but no render probe was possible in this subagent. Needs the coordinator's probe.

## Images (per scene, composited versions viewed)

- comp1 (Far From Home): nested airplane scene sits in the centre; **wife's + father's faces obscured by the nested image** (phone portal undersized in both s1 attempts). Known defect — see above.
- comp2 (Descending Home): airplane window contains the car scene; mother's nose tip just clears the nested edge; no seam. Excellent.
- comp3 (Airport Hugs): windshield contains the gate scene; hugs in the side windows; no seam. Excellent.
- comp4 (Walking the Plot): gate contains the handshake/laptop scene; **NRI's profile face half-sliced at the nested image's right edge** (minor). No seam rectangle.
- comp5 (Handshake Day): laptop screen shows the plot scene; handshake intact above; no seam. Excellent.
- comp6 (Rooted Again): anchor, unchanged — family on their plot at sunset, house-plan board, blank nameboard, NO finished house. Excellent.

## Site edits (vs backup `~/workspace/dive-story-rollout/pilot/ab-group/index-backup.html`)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` + `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`; `../site.js` and `../effects-newstyle.js` kept. All five references resolve to existing files.
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings verified byte-identical to the backup (6 listings, 6 photos, areas ["Bijnor Road"]); added brand {primary #101A35, accent #C9A35C}, story {S06, hindi_belt, golden_hour_cinematic}, 6 scenes, 3 chapters (H2 ch1; ch2 "Coming / Home."; ch3 "Rooted / Again.").
- Hero initial text = chapter 1; Next card = scene 2 ("Descending Home" / "Sunrise over the city"); loader "AB GROUP" / "THE NRI RETURNS".
- Section order now listings → insights → contact → about (about `<section>` moved byte-identical, verified); section comments renumbered.
- No "Demo Homes" text, no demo ribbon, no RERA, no prices anywhere. Shared files untouched (story-engine.js md5 matches the samples copy; `~/workspace/gh-deploy/dive-story-samples/` never modified). No push made.

## Needs review (for the parent/coordinator)

1. **Scene 1 faces** — the pilot's one open defect. Options: (a) authorise a second s1 regen with a much wider portal (e.g. a tablet/laptop screen instead of a phone, or the family watching a large TV); (b) accept comp1 as-is for the pilot. Do not ship to the client without this decision.
2. **Blank nameboard** — decide whether the pilot should composite "AB Group" onto the s6 nameboard (playbook §6 brand slot) or leave it blank.
3. **Live render probe** — run the coordinator's full-Chromium probe (chapters 1→2→3, dive release, 0 console errors, reduced-motion + no-WebGL fallbacks) before calling this pilot done.
