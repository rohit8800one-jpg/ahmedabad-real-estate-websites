# QA report — S04 · A Gift for Parents — Chhaya Property Dealers (Ahmedabad, pilot)

Pilot client for the story-dive rollout. Story S04, cast west, style documentary_natural, headline H1. No push made (coordinator pushes).

## QA gate (playbook §10)

- [x] Client name spelled exactly as `Chhaya Property Dealers` in headline ("Find Your Dream Home / with Chhaya Property Dealers"), loader ("CHHAYA PROPERTY DEALERS"), and throughout the page (10 occurrences, all exact)
- [~] Real logo composited (or `NEEDS_LOGO` logged) — PARTIAL: the site's existing `logo.webp` is present in the site folder and the text wordmark is unchanged, but no logo/name was composited onto the scene nameboard — the s6 nameboard is blank by design (samples precedent; no brand-slot compositing step was in this task). Needs a decision before rollout: composite the wordmark onto the blank s6 nameboard, or leave blank.
- [~] Seam test — PARTIAL: all 6 composited stills viewed. Transitions 1→2 (phone), 2→3 (window), 3→4 (model gate) and 4→5 (car window) read cleanly — next scene sits inside its portal, no sliced faces, no floating rectangle. Transition 5→6 shows a visible horizontal paste edge in the static composite: the top strip of the dark doorway interior above the bright dinner scene (comp5). The engine's feather + crossfade is designed to hide this in motion, but no live browser render check was run here (no browser in this session) — the coordinator's render check must confirm 5→6 in motion before sign-off.
- [x] Same person recognisable across scenes; hands and faces clean — son (short black hair, smart shirt), father (greying hair, simple shirt), mother (grey-streaked bun, cotton saree) recognisable in all 6. Minor: father wears glasses in s3/s6 but not in s2/s4/s5; hands clean in the final set.
- [x] No stray AI text anywhere in the images — phone screen blank, nameboard blank, model unlettered, no watermarks.
- [x] Ritual/iconography matches `ritual` (neutral) — lit lamp + marigold flowers only, no religious iconography.
- [x] No returns/appreciation claims anywhere (not applicable to S04; none present).
- [x] Footer disclaimer present; RERA shown only if provided — footer now reads "Demo listings — real properties replace them after the owner shares them. Visuals are representative." No RERA supplied, none shown. No prices anywhere (no ₹ symbol).
- [x] Call and WhatsApp buttons use the right number — verified by inspection: `tel:+919377126365` ×7, `wa.me/919377126365` ×3, display `+91 93771 26365` everywhere. Not live-clicked (no browser in this session).
- [x] Hero asset weight within target — 565 KB total (s1 86 KB, s2 115 KB, s3 81 KB, s4 102 KB, s5 101 KB, s6 80 KB — all ≤150 KB, all 1024×1024); `story-ring.js` 772,006 bytes; `node --check story-ring.js` OK.
- [x] Reduced-motion and no-WebGL fallbacks work — inherited unchanged from the shared `story-engine.js` / `story-style.css` (md5-verified untouched); not live-tested in this session.

## Verification (all run, no pushes)

- `node --check story-ring.js` OK; all 6 webp square 1024, ≤150 KB; hero total 565 KB ≤ 1.2 MB.
- References resolve: `../story-style.css`, `./story-ring.js`, `../story-engine.js`, `../site.js`, `../effects-newstyle.js` all exist; old `../new-style.css`, `../dive-ring.js`, `../dive-engine.js` references gone.
- Section order verified: listings < insights < contact < about; `#about` block moved byte-identical (verified against backup).
- SITE_CONFIG parses: scenes[6], chapters[3], brand `{#101A35, #7E8C6F}`, story `{S04, west, documentary_natural}`; name/wa/tel/displayPhone/areas (Ahmedabad)/photos (6)/listings (6) intact.
- Shared files untouched: repo-root `story-engine.js` / `story-style.css` md5 unchanged; `~/workspace/gh-deploy/dive-story-samples/` never modified.
- Backup of the original page: `~/workspace/dive-story-rollout/pilot/chhaya-property-dealers/index-backup.html`.

## Images

Generated 11 total, used 6, wasted 5. Wasted: v1 s1–s5 (kept in `raw/v1/`). Each was regenerated exactly once — the v1 set put people inside the central 50% paste zone (mother centred in the s2 window, faces behind the s4 windshield, the s1 hand holding the phone, father's hand on the s5 wall) and had portals far smaller than the paste square (phone ~28% wide, model gate ~22% wide), which would have sliced faces with the pasted next scene. The regens frame each portal to fill the central 50% with a plain/empty interior and all people at the far edges. The 5 PIL composites are pixel-diff 0 in the inner paste region.

## Deviations / needs review

1. s4 portal is a car side window, not the brief's car windshield: the regen reframed the arrival as the family leaning in at the car window (son far left, parents far right, street view through the glass). Arrival moment and portal-centred dive preserved; the windshield wording in story.json is kept from the brief.
2. comp3: the bottom of the pasted car scene shows the dark-blue car bonnet as a solid slab across the base of the model gate. Reads as a framed picture on the model; acceptable, but visible in the still.
3. comp5 (5→6): visible horizontal paste edge at the top of the dark doorway (see seam checkbox) — needs the coordinator's live render check.
4. s6 nameboard is blank (see logo checkbox).
5. "Demo listings" wording remains in the listings section and footer (pre-existing standing rule for demo listings; only "Demo Homes" text and any demo ribbon were banned — neither exists).
