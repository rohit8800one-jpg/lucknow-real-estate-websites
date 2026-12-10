# QA report — Aashra Group Property · S01 The Happy Family (pilot)

Client: Aashra Group Property, Lucknow, Uttar Pradesh · phone +91 75659 30111 ·
story S01, cast hindi_belt, style soft_morning_pastel, headline H1, accent #D9A7A0.
Built 2026-12-10. No push (coordinator pushes).

## QA gate (playbook §10) — honest verdicts

- [~] **PARTIAL — Client name exact in headline, loader; nameboard blank.** Headline
  "Find Your Dream Home / with Aashra Group Property", loader-name "AASHRA GROUP
  PROPERTY" (caps form, same convention as the S05 sample), loader-sub
  "THE HAPPY FAMILY". The s6 nameboard is BLANK — no logo/name compositing step
  exists in this pilot build (same as the S05 sample); the real name was not
  composited onto the nameboard or the s4 keys tag. Needs a compositing pass if
  the rollout requires branded props.
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path for
  this client, so the site uses its text wordmark. No logo was invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe was possible
  from this build (no browser in this subagent); still-image review of the 5
  composited scenes only — see "Seam verdict" below. The coordinator's live
  desktop + mobile scroll check is still required before this counts as passed.
- [~] **PARTIAL — Same family recognisable, with AI variation.** Outfits are
  consistent in all 6 scenes (father checked shirt, mother mint salwar kameez,
  children navy school uniforms, daughter two braids). Faces vary slightly
  scene to scene, as in every sample — same people, not identical renders.
  Hands and faces clean in all used images; no extra fingers or distorted hands
  visible. Children only in wholesome everyday settings, fully clothed.
- [x] **PASS — No stray AI text.** No legible text, logos or watermarks anywhere.
  Laptop screen (s3), brochure pages (s1), nameboard (s6) and keys tag (s4) are
  all blank. Only illegible marks: faint document lines on the s3 desk papers
  and blurred wall posters in s1/s3 — not readable as words.
- [x] **PASS — Ritual neutral.** Sweets + a lit lamp only; no religious iconography.
- [x] **PASS — No returns/appreciation claims anywhere** (S01 story; no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel:+917565930111 and wa.me/917565930111 links present in the call card, visit
  card, footer and SITE_CONFIG (wa/tel 917565930111, displayPhone +91 75659 30111).
- [x] **PASS — Hero weight within target.** 463 KB total (s1 98 KB, s2 82 KB,
  s3 78 KB, s4 68 KB, s5 72 KB, s6 76 KB — all ≤150 KB); 6 × 1024×1024 webp;
  story-ring.js 632,638 bytes. `node --check story-ring.js` OK. All 5 PIL
  composites pixel-diff 0 in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies); engine keeps the no-WebGL fallback (scene 1 still) and
  reduced-motion handling from the base build.

## Seam verdict (honest) — still-image review only, no live render

The v2 mechanical paste is pixel-exact (diff 0), and after the s2–s5 regens the
portals read as frames containing the next scene:

- 1→2 brochure → model: reads as the next scene inside the brochure. WEAK SPOT:
  the s1 son's face is half-hidden behind the paste's right edge and the s2
  father's face is half-cut at the paste's left edge. s1 already used its one
  regen, so this could not be fixed in this build.
- 2→3 model gate → laptop: the paste sits inside the model gate; only small
  face slivers at the paste's left/right edges (s3 parents), comparable to the
  S05 sample's accepted edge cuts.
- 3→4 laptop → front door: clean — the next scene reads as the laptop screen,
  laptop bezel frames the paste.
- 4→5 front door → window: clean — the doorway frames the paste, keys + blank
  tag intact at the bottom.
- 5→6 window → sofa: clean — the window frame aligns with the paste edges, no
  face is sliced, family on the sofa whole.

Net: transitions 3→4, 4→5, 5→6 look seamless in stills; 1→2 and 2→3 are
borderline (edge face slivers, same class as S05's accepted cuts, but 1→2 is
the weakest). A live scroll probe is still required — the stills cannot prove
the engine's feather + crossfade hides the edges in motion.

## Images

Generated 11 total, used 6 (the current s1–s6). Wasted 5, all superseded by a
single regen each (kept in `~/workspace/dive-story-rollout/pilot/aashra-group-property/raw/`):
- orig s1 — brochure lay flat at the bottom of the frame; the paste would have
  covered both parents' faces.
- orig s2, s3, s4, s5 — parents leaned in with faces inside the central 50%
  square; the first composite run sliced faces at every paste edge.
Regens used wide edge-framing (faces fully in the outer border, portal filling
exactly the central 50%). Originals kept as `orig-s2.webp` … `orig-s5.webp`
plus the `media-generation-*` files.

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept). All five references resolve.
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #D9A7A0), story (S01 / hindi_belt / soft_morning_pastel) and 6
  scenes added. Parses cleanly.
- Hero initial text = chapter 1 (Find Your Dream Home / with Aashra Group
  Property / Scroll to begin your story.); Next card = scene 2 (The Site Visit
  / A model of the dream); loader-sub = THE HAPPY FAMILY.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical, including its
  "2 · ABOUT" comment, which now reads as section 2 while sitting last —
  cosmetic only; renumbering was out of scope for a byte-identical move.
- No "Demo Homes" text anywhere (0 hits); no RERA; no prices. Demo-listings
  wording kept as-is per the standing listings rule.
- Shared files untouched: story-engine.js / story-style.css md5-identical to the
  dive-story-samples copies. `~/workspace/gh-deploy/dive-story-samples/` untouched.
