# Swipe / inspo library (v0)

First pass built **2026-11-12 17:36 JST**; harvest pass 2 checkpoint **17:49–17:53 JST**; concept tags added **17:58 JST**; Breakoutlab Drive ingest **18:10 JST**; harvest pass 2 resumed and finished **18:11–18:32 JST** (IG search merge, download+frames, concept retag); **data-quality pass 18:36–18:56 JST** (client attribution, first-pass download retry, 49 Drive-connector images, visual retag). Alan’s request via CoS, 12.11.2026 17:05 JST: one library of reference ads clients sent Aditor. Due Fri 13.11 18:00 JST.

Index: [`index.csv`](index.csv) · [`index.json`](index.json). One row per unique ad, deduped by normalized URL.

## Totals

- **Ads (unique URLs):** 2641 (SW-0001–SW-2641, contiguous, not renumbered)
- **Client brands (real Aditor clients):** 80 (1,493 rows). **`client=UNKNOWN`:** 1,148 (43.5%) — sender/editor/EA names and generic buckets are no longer used as the client.
- **With frames / OK:** 1,087
- **DEAD:** 11 (YouTube “this video is not available” / account terminated — confirmed)
- **INCOMPLETE:** 1,543

Index fields now include `sent_by` (who shared the swipe, when known) and `source_role` (`client` / `internal` / `editor` / `unknown`). `source_role` is who shared it, not who the ad is for. 1,844 rows have a blank `sent_by` (most Trello cards have no author). `source_role`: unknown 1,620, internal 865, editor 128, client 28.

### Top 5 real client brands by volume

| Client | Ads |
|---|---:|
| Levide | 201 |
| Bawldy | 107 |
| Veda Naturals | 93 |
| EcomPro GmbH | 68 |
| Douxds | 63 |

### By platform

| Platform | Ads |
|---|---:|
| file | 493 |
| instagram_reel | 280 |
| youtube | 275 |
| google_drive | 241 |
| meta_ad_library | 224 |
| tiktok | 218 |
| instagram_post | 210 |
| facebook | 152 |
| atria | 124 |
| instagram | 121 |
| magicbrief | 88 |
| foreplay | 65 |
| youtube_shorts | 59 |
| instagram_story | 19 |
| x | 19 |
| frameio | 17 |
| hookd | 11 |
| swipekit | 10 |
| trendtrack | 4 |
| tiktok_ad_library | 3 |
| topads | 3 |
| (blank) | 3 |
| milanote | 1 |
| vimeo | 1 |

### By primary source_type

| Source | Ads (primary, after URL dedupe) |
|---|---:|
| trello | 1277 |
| slack | 810 |
| drive | 537 |
| local_repo | 17 |

## Layout

- Media (when downloaded): `swipes/<client-slug>/<id>/video.mp4` (or `image.*`). **Gitignored** so the repo stays small. **Paths keep the original slug** from harvest time (e.g. `swipes/drive/SW-1956/`, `swipes/aditor-ad-inspo/SW-1720/`) even after `client` was corrected to a real brand or `UNKNOWN`. Paths were not mass-renamed.
- Keyframes: `swipes/<client-slug>/<id>/frames/01.jpg` … cap 20, scale 540w, scene-change `gt(scene,0.3)` plus first frame (`ffmpeg`). **Committed.** Animated webp that ffmpeg could not decode were framed with a PIL first-frame fallback (SW-1723, SW-1727).
- `yt-dlp` used from `/workspace/.venv/bin/yt-dlp` (symlink to `/home/box/bin/yt-dlp`); `ffmpeg` at `/usr/bin/ffmpeg`.
- Fields left **blank** when unknown. Quotes in `why_client_sent_it` are verbatim excerpts from the source (truncated at 800 chars with …). Metadata is never invented.
- A URL shared by more than one client appears **once** (dedupe by normalized URL). The row keeps the source with the strongest evidence (local file, then a why-quote, then a client name).

## Client attribution (data-quality pass, 18:56 JST)

`client` is an official Aditor client brand only when the source context is explicit: a Trello client board, a Slack brand channel (e.g. `#bawldy-x-aditor`, `#vedanaturals-creativepipeline`), a Drive folder or filename that clearly is that brand (`douxds_inspo`, `Ultra Cleanse Douxds`, `GotVitalvacSwipe.png`, `Glow25_InspoAd_Hook1_v2.mp4`), or a brief-doc title. The official list is `_brands_live.json` plus Trello client boards, excluding Demo/Test/Training/Editoren/shawn-test/My Trello board/Kappa/Gen Aditor. Aliases are canonicalized (levide→Levide, 28pilates→28Pilates, freiheitmedia→Freiheit Media, glow25→Glow25 / DailyRituals, aditor-mammaly→mammaly (Peturo GmbH), etc.).

Otherwise `client=UNKNOWN`, and the person or channel name is kept in `sent_by` when it is a sender (not a brand). This corrects the previous top-volume buckets: `drive` (318), `patryk matuszak` (86), `Queenie-ann Blanco` (80 — Alan’s EA, not a client), `booked-meetings` (50), `oguz-virtual-assistance`, `Tobias Goß`, `Tim-Maurice` (Partner/QA → `source_role=internal`), `aai-aditorai`, `aditor-editing`, editor names (Baran, Jerome, Bao, Konrad, Zahra, nassim is not on the official editor roster so `source_role=unknown`), and generic Drive collections (`Static Inspo`, `Aditor Ad Inspo`, `Aditor House Statics`, `Best Performers`, `Inspo ProductGallery`, `_INSPO`). “Aditor Ad Inspo” and “Aditor House Statics” are Alan’s swipe collections, not the Aditor client — they are `UNKNOWN` / `source_role=internal`. The Trello **Aditor** board (36 rows) stays as the Aditor client.

Person-clients that have an official client board are kept when the source is that board or their brand channel: Timothy Mitchum, Federico Crespi, Olivia Morasch, Lior, Joel Sorenson, Brian Gonzalez, Fabio Bär, Joey Bertschler. Competitor/inspo folder names that are not official Aditor clients (LARQ, Moft, Ryze, Zima, Emuaid, WINPRO, etc.) stay `UNKNOWN`. Filename-token matches are only for known official brands. Why-text is not scanned for loose brand mentions.

## Status values

- **OK** — local media present and at least one keyframe extracted.
- **DEAD** — 404 / removed / expired, confirmed on fetch.
- **INCOMPLETE** + reason — link kept, not downloaded (login/ACL, Meta Ad Library, IG often needs cookies, first-pass cap, named reference without a URL, etc.).

## Concept tags

Added **2026-11-12 17:58 JST**; pass-2 visual retag of newly framed rows **18:32 JST**; data-quality visual retag of newly framed first-pass retries and 49 Drive-connector images **18:56 JST**. Every row has `concept_primary`, optional `concept_secondary`, and `concept_evidence` (a short cite of the frame, why-quote, Trello card, or filename that supported the tag). Evidence is required. **UNCLEAR** when evidence is thin — this is not a guess, and a blank is not filled in.

### Method

- Sources consulted, in order: explicit `Format:` / `**Format:**` lines in the source text (describes the swipe itself); Trello card names, attachment names, and why-quotes from `/workspace/swipes-harvest/trello/`; Slack/Drive `why_client_sent_it`; Drive file/folder names; then a visual pass of first-pass framed ads (first frame, `frames/01.jpg`, reviewed as labeled contact sheets) and, in pass 2, contact sheets of all **310 UNCLEAR newly-framed** rows (54 stills + 256 videos). Later frames were not exhaustively reviewed. Existing solid text tags were not overridden. 130 of those 310 got a visual tag; 180 stayed UNCLEAR after the frames were looked at.
- Tags fire only on concept-defining language or a clear visual cue (on-screen “3 Reasons…”, a designed static still, a microphone at a market, a 3D/2D animated character, first-person product testimony on screen, a how-to title, etc.). A person talking to camera is **not** enough by itself to call UGC, founder, or talking head — those overlap, so the row stays UNCLEAR unless the text or a clear spokesperson setup (e.g. a news desk) decides it.
- False friends skipped: “in review” / “Tiktok Review 11”, “Dont’s: Memes”, “other statics are getting finished”, Aditor-internal “Demo-Ad”, bare funnel language (“solution aware”), editor-instruction “VO : male” (that is a deliverable note, not the swipe’s format).
- Secondary is set only when a second concept is also clearly evidenced and is not just an overlap (talking head is not repeated under UGC/founder).
- Data-quality pass: only rows that **newly** had frames were visually tagged (first-pass retry + 49 Drive images). Solid prior text tags were not overridden. 100 new visual tags from contact sheets of `frames/01.jpg` (50 static, 20 claymation/animation, 14 UGC testimonial, 6 us-vs-them, 6 listicle, 2 before/after, 1 skit/meme, 1 green-screen). 294 newly-framed rows stayed UNCLEAR after the frames were looked at. Same conservative rule: a person talking to camera is not enough for UGC / founder / talking head.

### Taxonomy

Starting set from the 12.11 briefing, plus three extensions that showed up as explicit format labels (`talking head`, `explainer`, `song ad`, `voiceover`). Definitions:

| Concept | Means | Typical evidence |
|---|---|---|
| UGC testimonial | Customer/creator talking about using the product, or an explicit UGC label | `UGC`, testimonial, Kundenstimme, creator selfie, first-person product testimony on screen |
| founder story | The founder is the protagonist / “Founder Ad” | `Founder ADs`, Gründer, “founder story” |
| problem-solution | Explicit problem→solution structure (not a loose product claim) | `Problem-Solution`, `Problem→Solution Aware` as a format label |
| us-vs-them | Us vs the alternative / “unlike those other…” | `us-vs-them`, “isn’t like those other…”, on-screen “X vs. Y” comparison |
| unboxing/demo | Unboxing, how-to, or a product demo of the advertised item | `unboxing`, `product demo`, on-screen “How to…”, product held/demonstrated to camera |
| listicle | Numbered-list ad | `listicle`, “3 reasons”, “5 things”, “5 SIGNS…”, Hörgeräte-Ranking |
| before/after | Before/after or Vorher/Nachher transformation | `before vs after`, `vorher/nachher` |
| skit/meme | Scripted sketch or meme format | `skit`, `skit-dialogue`, `drama skit`, on-screen meme layout — not “Dont’s: Memes” |
| street interview | Man-on-the-street / vox pop | `street interview`, Straßeninterview, microphone at a market/street |
| podcast clip | Podcast or podcast-style set | `podcast`, `podcast-style`, `podcast ad` |
| VSL/advertorial | Video sales letter or advertorial | `VSL`, `Mini VSL`, `advertorial` |
| static | Designed still / static image ad (not “a JPEG of a video”) | `static ad`, `Statics` folder, designed headline+product still |
| claymation/animation | Claymation, 2D/3D animation, cartoon, Pixar/Disney-style | `animation`, `cartoon`, `claymation`, `Disney Style`, animated character on frame |
| green-screen | Green-screen as the format | `green screen`, `greenscreen` |
| talking head *(extension)* | Person addressing camera as spokesperson, not clearly UGC or founder | `talking head`, `talking-head`, news-anchor desk |
| explainer *(extension)* | Whiteboard / explainer format | `explainer`, “erklärt … am Whiteboard”, `Whiteboard-Explainer` |
| song ad *(extension)* | Song / jingle ad (often Suno) | `Suno song ad`, `Suno AI Song Ad` |
| voiceover *(extension)* | Voiceover is the named format of the swipe (not an editor “VO : male” note) | `Format: … voiceover`, “Third-person VO ad”, “female voiceover narrator” |
| UNCLEAR | Evidence too thin to pick a concept without guessing | cited as `thin: …` |

### Primary-concept split
| Concept | n | % of all (n=2641) | % of tagged (n=811) |
|---|---:|---:|---:|
| UNCLEAR | 1830 | 69.3% | — |
| static | 170 | 6.4% | 21.0% |
| UGC testimonial | 168 | 6.4% | 20.7% |
| claymation/animation | 122 | 4.6% | 15.0% |
| VSL/advertorial | 80 | 3.0% | 9.9% |
| podcast clip | 65 | 2.5% | 8.0% |
| unboxing/demo | 41 | 1.6% | 5.1% |
| listicle | 38 | 1.4% | 4.7% |
| talking head | 31 | 1.2% | 3.8% |
| street interview | 19 | 0.7% | 2.3% |
| before/after | 14 | 0.5% | 1.7% |
| green-screen | 13 | 0.5% | 1.6% |
| voiceover | 11 | 0.4% | 1.4% |
| skit/meme | 10 | 0.4% | 1.2% |
| founder story | 9 | 0.3% | 1.1% |
| us-vs-them | 8 | 0.3% | 1.0% |
| explainer | 6 | 0.2% | 0.7% |
| song ad | 4 | 0.2% | 0.5% |
| problem-solution | 2 | 0.1% | 0.2% |

**UNCLEAR:** 1830 of 2641 (69.3%). Tagged (any non-UNCLEAR primary): 811 (30.7%).

### Top 3 primary concepts by real client (top 5 by volume)

- **Levide** (n=201): UNCLEAR (128), UGC testimonial (19), claymation/animation (15)
- **Bawldy** (n=107): UNCLEAR (86), claymation/animation (9), listicle (3)
- **Veda Naturals** (n=93): UNCLEAR (32), VSL/advertorial (27), UGC testimonial (12)
- **EcomPro GmbH** (n=68): UNCLEAR (59), static (6), voiceover (2)
- **Douxds** (n=63): UNCLEAR (40), podcast clip (6), VSL/advertorial (5)

Previously reported (for continuity; these are real clients, not the old sender buckets): **Timothy Mitchum** (n=58), **Breakoutlab** (n=28, after Drive-folder ingest): UGC testimonial (20), UNCLEAR (4), before/after (2), claymation/animation (1), podcast clip (1). The old volume leaders `drive`, `patryk matuszak`, and `Queenie-ann Blanco` are now `UNKNOWN` (see Client attribution).

## Coverage

Every source scanned is listed, including zero counts. Method is stated per row.

### Trello — 133 boards (all Active, Trial, past/closed visible to the Player token)

Method: read-only GET via existing `TRELLO_KEY`/`TRELLO_TOKEN` in `/workspace/tim-editor-ops/.trello.env` (account `@Player` / aditorteam1). `GET /members/me/boards?filter=all`, then per board `GET /boards/{id}/cards?filter=all` (desc, attachments, checklists) and `GET /boards/{id}/actions?filter=commentCard` (paginated). **No writes, no new tokens, no cookie scraping.** 9260 cards, 19559 comments scanned. 0 API errors.

| Board | State | Cards | Comments | Ads found | URL |
|---|---|---:|---:|---:|---|
| 28Pilates | closed | 55 | 46 | 13 | https://trello.com/b/ZTcl20d0/28pilates |
| 305 Care | closed | 11 | 47 | 0 | https://trello.com/b/EbCDkmTP/305-care |
| A D K Trading FZE | closed | 9 | 0 | 0 | https://trello.com/b/FCccTSul/a-d-k-trading-fze |
| Adelira | closed | 20 | 68 | 0 | https://trello.com/b/qYUdZdGL/adelira |
| Aditor | open | 175 | 297 | 38 | https://trello.com/b/1MgwKBHI/aditor |
| Aditor Training | closed | 4 | 0 | 0 | https://trello.com/b/A0wVYqfW/aditor-training |
| Aditor Training | closed | 30 | 15 | 1 | https://trello.com/b/xGaioDBG/aditor-training |
| Aditor Training | Test Cards | open | 90 | 2 | 21 | https://trello.com/b/NM1UUPuC/aditor-training-test-cards |
| Aditor | Content Pipeline | open | 14 | 1 | 0 | https://trello.com/b/aCxTINYB/aditor-content-pipeline |
| Aditor | Editoren | closed | 315 | 0 | 1 | https://trello.com/b/pKXBlC4L/aditor-editoren |
| Aditor | Kappa Center | closed | 346 | 0 | 0 | https://trello.com/b/22RswVVj/aditor-kappa-center |
| AgelessRx | open | 9 | 19 | 0 | https://trello.com/b/Mncmm83B/agelessrx |
| Alder | closed | 55 | 36 | 13 | https://trello.com/b/Qg084Lbb/alder |
| Aloha Club | closed | 11 | 8 | 6 | https://trello.com/b/7yAxUsZT/aloha-club |
| audibene GmbH | open | 60 | 362 | 28 | https://trello.com/b/xreMwX1D/audibene-gmbh |
| Bawldy | open | 337 | 712 | 106 | https://trello.com/b/k9q22m5t/bawldy |
| Beinfit / Swivy | open | 220 | 451 | 4 | https://trello.com/b/qsqPwohi/beinfit-swivy |
| Bingdu | closed | 8 | 1 | 0 | https://trello.com/b/fL2BJQco/bingdu |
| Biotikur | closed | 9 | 11 | 9 | https://trello.com/b/uzzG88xQ/biotikur |
| Breakoutlab | closed | 19 | 27 | 4 | https://trello.com/b/FpeKkWzQ/breakoutlab |
| Brian Gonzalez | closed | 22 | 7 | 7 | https://trello.com/b/xeCTwBu1/brian-gonzalez |
| Buchmann | open | 90 | 264 | 0 | https://trello.com/b/37AsIyxb/buchmann |
| ByNoria | open | 10 | 21 | 9 | https://trello.com/b/xHTD5k08/bynoria |
| Care & Bloom | closed | 23 | 25 | 0 | https://trello.com/b/oUupXXq1/care-bloom |
| Cheech & Chong | closed | 26 | 108 | 3 | https://trello.com/b/Irv9729s/cheech-chong |
| Clubwell | closed | 19 | 33 | 2 | https://trello.com/b/xjvsYsTi/clubwell |
| Cuppings | closed | 17 | 44 | 5 | https://trello.com/b/cZf40Zjn/cuppings |
| DailyBioLabs | closed | 39 | 63 | 18 | https://trello.com/b/KQopt7K8/dailybiolabs |
| Demo Board | open | 31 | 0 | 0 | https://trello.com/b/cx6SwtqA/demo-board |
| Doctor Vitals | closed | 6 | 4 | 0 | https://trello.com/b/150hd1u8/doctor-vitals |
| Douxds | open | 142 | 551 | 50 | https://trello.com/b/SwB4mRoi/douxds |
| Dr Franks | closed | 28 | 87 | 18 | https://trello.com/b/jfHxCt2c/dr-franks |
| DreamyKissen | closed | 18 | 16 | 6 | https://trello.com/b/CN7C59DX/dreamykissen |
| EcomPro GmbH | open | 2630 | 3974 | 67 | https://trello.com/b/IaQnUuno/ecompro-gmbh |
| Erste Hilfe Kinder Kurs | open | 6 | 0 | 0 | https://trello.com/b/JFDtprG0/erste-hilfe-kinder-kurs |
| Fabio Bär | open | 18 | 15 | 2 | https://trello.com/b/iUDwldY0/fabio-b%C3%A4r |
| Federico Crespi | closed | 41 | 109 | 35 | https://trello.com/b/XCk8rKBR/federico-crespi |
| Forward Health GmbH | open | 212 | 897 | 22 | https://trello.com/b/9pxOmM5r/forward-health-gmbh |
| Freiheit Media | open | 112 | 523 | 9 | https://trello.com/b/kQdZRyaL/freiheit-media |
| Futter Vergleich | open | 8 | 16 | 8 | https://trello.com/b/GNn3xN84/futter-vergleich |
| Gen Aditor - Production | open | 10 | 2 | 0 | https://trello.com/b/P3ajNKaV/gen-aditor-production |
| Get A Drip | closed | 13 | 30 | 0 | https://trello.com/b/lI0PZFq2/get-a-drip |
| Glow25 / DailyRituals | open | 263 | 1453 | 29 | https://trello.com/b/tgdISVZ5/glow25-dailyrituals |
| Golden Saffron | closed | 6 | 6 | 2 | https://trello.com/b/6G9kr7oq/golden-saffron |
| Gracen App | open | 73 | 84 | 40 | https://trello.com/b/DTrXI3Mn/gracen-app |
| iScent | closed | 8 | 1 | 0 | https://trello.com/b/VDkUZBAc/iscent |
| Joel Sorenson | closed | 54 | 72 | 10 | https://trello.com/b/bfRE4LYN/joel-sorenson |
| Joey Bertschler | open | 7 | 3 | 0 | https://trello.com/b/laTxhjpG/joey-bertschler |
| K&O Solutions Limited | closed | 4 | 0 | 0 | https://trello.com/b/k2gzDTq2/ko-solutions-limited |
| Kappa Board | closed | 0 | 0 | 0 | https://trello.com/b/329Yl3fJ/kappa-board |
| Keller Gesundheitspflege GmbH | closed | 101 | 290 | 5 | https://trello.com/b/vmIMYpD1/keller-gesundheitspflege-gmbh |
| Kim & Kimmy | closed | 15 | 10 | 1 | https://trello.com/b/4JZJvuX1/kim-kimmy |
| Levide | open | 652 | 1512 | 201 | https://trello.com/b/LMARE5GN/levide |
| Liebscher & Bracht | open | 1 | 9 | 0 | https://trello.com/b/mhsW2rJy/liebscher-bracht |
| Liebscher & Bracht Schmerzfrei GmbH | open | 10 | 8 | 1 | https://trello.com/b/LDfH60Um/liebscher-bracht-schmerzfrei-gmbh |
| Lift | closed | 9 | 25 | 0 | https://trello.com/b/0rjUWVts/lift |
| Lior | open | 178 | 339 | 12 | https://trello.com/b/ho2xRIzC/lior |
| LOTUS | closed | 9 | 47 | 0 | https://trello.com/b/Tf7FYHom/lotus |
| Lucinn | closed | 24 | 61 | 26 | https://trello.com/b/lvJDvLiX/lucinn |
| Lucky & Loyal | open | 44 | 134 | 9 | https://trello.com/b/qxninwbn/lucky-loyal |
| LUVEA | open | 1 | 3 | 0 | https://trello.com/b/C0rScWct/luvea |
| LVRG | closed | 23 | 49 | 21 | https://trello.com/b/6jXxnmR1/lvrg |
| mammaly (Peturo GmbH) | closed | 146 | 845 | 59 | https://trello.com/b/eTbGk1zt/mammaly-peturo-gmbh |
| Matter | closed | 68 | 157 | 19 | https://trello.com/b/dOQGhCSZ/matter |
| Meine Studios | closed | 10 | 0 | 0 | https://trello.com/b/s4hREkMO/meine-studios |
| METAFIT PHARMA SOLUTIONS LLC | closed | 4 | 0 | 0 | https://trello.com/b/TScuqZ02/metafit-pharma-solutions-llc |
| My Trello board | open | 2 | 0 | 0 | https://trello.com/b/rEQTEvNO/my-trello-board |
| MYND Organics | closed | 108 | 260 | 11 | https://trello.com/b/rAU1hVpd/mynd-organics |
| Naturida | closed | 13 | 56 | 4 | https://trello.com/b/kCaPHor0/naturida |
| Naturrise | open | 23 | 34 | 0 | https://trello.com/b/zuxtoOEM/naturrise |
| Nicholas | closed | 9 | 3 | 0 | https://trello.com/b/15tHHdzu/nicholas |
| Noaré | closed | 7 | 3 | 0 | https://trello.com/b/hFgp5CAA/noar%C3%A9 |
| Norman Teo | closed | 10 | 1 | 0 | https://trello.com/b/V2d2ezYw/norman-teo |
| Novaliv | closed | 11 | 10 | 0 | https://trello.com/b/OTBo3RBV/novaliv |
| Novasabers | closed | 7 | 7 | 1 | https://trello.com/b/Dzx1V7d6/novasabers |
| NurseBabes | closed | 15 | 49 | 3 | https://trello.com/b/DrR7JIOj/nursebabes |
| Olivia Morasch | closed | 33 | 73 | 4 | https://trello.com/b/4CWTfs7E/olivia-morasch |
| Parrot Ai | closed | 22 | 32 | 3 | https://trello.com/b/JIULQodD/parrot-ai |
| PEAQ Skin | open | 100 | 190 | 26 | https://trello.com/b/qbcfVLxS/peaq-skin |
| Plants are Purple | closed | 22 | 25 | 39 | https://trello.com/b/pYb3ltp9/plants-are-purple |
| Power / Sleep Bites | closed | 8 | 4 | 3 | https://trello.com/b/EV0Dg0gb/power-sleep-bites |
| Powercleany | closed | 34 | 137 | 1 | https://trello.com/b/tO1XtRdU/powercleany |
| Proof Brother | closed | 155 | 416 | 7 | https://trello.com/b/WHUNfJWb/proof-brother |
| Purevia Naturals | closed | 23 | 11 | 1 | https://trello.com/b/OHWyUtxZ/purevia-naturals |
| Raindrop | closed | 22 | 26 | 1 | https://trello.com/b/Kd0KU5nH/raindrop |
| Reishi Therapy | closed | 115 | 192 | 5 | https://trello.com/b/GqAbaMZT/reishi-therapy |
| Rrezon | closed | 29 | 78 | 6 | https://trello.com/b/m6RL9OCZ/rrezon |
| Rugsak | open | 42 | 116 | 7 | https://trello.com/b/WVa7TgeQ/rugsak |
| Sassy Saints B.V. | closed | 9 | 38 | 2 | https://trello.com/b/q80kx9k0/sassy-saints-bv |
| Schema M | closed | 14 | 10 | 0 | https://trello.com/b/DpvDDnGa/schema-m |
| Shape Republic GmbH | closed | 13 | 10 | 1 | https://trello.com/b/rFdGgtgl/shape-republic-gmbh |
| shawn-test | open | 22 | 0 | 1 | https://trello.com/b/zcZZlIsy/shawn-test |
| Shifaa Naturals | closed | 8 | 5 | 1 | https://trello.com/b/0hT1CJTH/shifaa-naturals |
| smart.engineered GmbH & Co. KG | closed | 15 | 47 | 6 | https://trello.com/b/qVmwnG7I/smartengineered-gmbh-co-kg |
| Solara | closed | 7 | 4 | 0 | https://trello.com/b/o3POWt01/solara |
| Soleya Scrubs | closed | 7 | 19 | 0 | https://trello.com/b/3YgGywEp/soleya-scrubs |
| Source Werbeartikel | closed | 80 | 47 | 0 | https://trello.com/b/hscQNudQ/source-werbeartikel |
| Step One Clothing UK | closed | 32 | 14 | 0 | https://trello.com/b/VMEFvtRa/step-one-clothing-uk |
| Sultan of Style | closed | 32 | 82 | 0 | https://trello.com/b/S0sdRwKa/sultan-of-style |
| Swen | closed | 4 | 0 | 0 | https://trello.com/b/HpVHpUzJ/swen |
| Syxgott Parfum | closed | 9 | 10 | 0 | https://trello.com/b/XeGivdD1/syxgott-parfum |
| TANIT | closed | 27 | 27 | 8 | https://trello.com/b/eHMmALwr/tanit |
| Terra Health | closed | 26 | 120 | 22 | https://trello.com/b/OadfPZJI/terra-health |
| TerraTherapy | closed | 9 | 14 | 4 | https://trello.com/b/vycvxCUE/terratherapy |
| testboard | closed | 1 | 0 | 0 | https://trello.com/b/xfjoyMDr/testboard |
| testbrand | closed | 6 | 0 | 0 | https://trello.com/b/seq1sKJl/testbrand |
| Testcompany | open | 2 | 3 | 0 | https://trello.com/b/NA8slW22/testcompany |
| Testcompany | closed | 0 | 0 | 0 | https://trello.com/b/65kEyU2C/testcompany |
| Testcompany | closed | 0 | 0 | 0 | https://trello.com/b/g2DV57un/testcompany |
| Testcompany | closed | 0 | 0 | 0 | https://trello.com/b/X8syHA21/testcompany |
| Testcompany | closed | 0 | 0 | 0 | https://trello.com/b/ByAa6wB3/testcompany |
| Testcompany | closed | 0 | 0 | 0 | https://trello.com/b/uCXlTjGI/testcompany |
| Testcompany | closed | 7 | 0 | 0 | https://trello.com/b/KJSUYP0s/testcompany |
| Testcompany | closed | 8 | 0 | 0 | https://trello.com/b/Ot3sxoNV/testcompany |
| Testcompany | closed | 11 | 24 | 0 | https://trello.com/b/cFMmbnjE/testcompany |
| testunternehmen | closed | 4 | 0 | 0 | https://trello.com/b/wLHyBfvo/testunternehmen |
| The Good Life Investment Corporation | closed | 43 | 73 | 12 | https://trello.com/b/4FL8KDuG/the-good-life-investment-corporation |
| The Nerve Brand | closed | 28 | 23 | 17 | https://trello.com/b/NPsxB6SB/the-nerve-brand |
| Tim Kunde Test Board | closed | 9 | 1 | 0 | https://trello.com/b/LXFEKIcQ/tim-kunde-test-board |
| Timothy Mitchum | closed | 155 | 607 | 59 | https://trello.com/b/Qyq7sVdm/timothy-mitchum |
| Trimrx | closed | 147 | 375 | 42 | https://trello.com/b/PyfmP1er/trimrx |
| Trufollic | closed | 12 | 27 | 1 | https://trello.com/b/MPbYddxH/trufollic |
| Try Youth | closed | 16 | 53 | 0 | https://trello.com/b/IFHTOQv6/try-youth |
| TryJello | closed | 10 | 21 | 1 | https://trello.com/b/daV3EkC7/tryjello |
| TryNovia | closed | 45 | 59 | 2 | https://trello.com/b/wRdCasHG/trynovia |
| Veda Naturals | open | 351 | 1559 | 87 | https://trello.com/b/oF21bNTc/veda-naturals |
| Velantra | closed | 30 | 21 | 3 | https://trello.com/b/Gj9LfSwP/velantra |
| Veloura | open | 56 | 147 | 23 | https://trello.com/b/oymrtNzd/veloura |
| Vital Growth UG | open | 65 | 252 | 9 | https://trello.com/b/7xPUsvW0/vital-growth-ug |
| VitalVac | open | 67 | 116 | 20 | https://trello.com/b/YbCPZGro/vitalvac |
| Volumane | closed | 20 | 9 | 2 | https://trello.com/b/f7Aql4Vg/volumane |
| Voya Barefoot | closed | 11 | 18 | 1 | https://trello.com/b/Z0bjNU9x/voya-barefoot |
| Zippit B.V. | closed | 4 | 1 | 0 | https://trello.com/b/xMIASbqk/zippit-bv |

### Slack — workspace `aditorinc` (Alan’s user-Slack connector, U04NRHWBSMT)

Method: **workspace-wide search** (not a full history dump of every channel) via `slack_search_public_and_private`, plus a **full read** of `#inspo` (C0AR859UBSM) and `#format-swipe-inbox` (C0BJC1D3FU2). Searches (paginated, 20/page, sort=timestamp): `ads/library` (5 pages, complete), `tiktok.com` (3, complete), `instagram.com/reel` (10, complete), `instagram.com/p` (6, complete), `beispiel` (3, complete), `referenz` (2, complete), `swipekit` (1, complete), inspo messages (9, complete), inspo files (4, complete), tiktok keyword (10, complete), youtube (13, complete). **`instagram.com` keyword search is complete** (20 pages; page 20 had 7 results and “End of results”, oldest 2023-11-30). **`instagram` keyword search is complete**: pages 1–20 hit Slack’s 20-page search cap (page 21 returned `page_limit_exceeded`; oldest on page 20 was 2024-06-06 19:11 JST); a follow-up with the same keywords and `has:link before:2024-06-06` ran to completion (5 pages, 91 messages, oldest 2023-03-13; a May-2024 gap check returned no results). Filters included `has:link`. Pages 16 onward plus the date-window dumps were merged into the index on 2026-11-12 18:22 JST: **104 new rows (SW-2538–SW-2641)**, existing IDs and concept columns preserved, 0 why-quotes filled. Slack Connect (55 shared channels) and 175 public/private channels listed; DMs paginated to completion (271 DMs). Full 1:1 DM history was not dumped.

Read-only: no posts, comments, reactions, or messages to clients/editors. Known ACL: Slack file `F0AB2Q03ANS` in `#28pilates-aditor-ads` (C09FFKKLJUU) is marked INCOMPLETE (`file_not_found` / external-guest ACL); no workaround.

| Channel | Type | Slack Connect | Archived | Ads found | ID |
|---|---|---|---|---:|---|
| #general | Public Channel |  | No | 2 | C04NE0BNAAK |
| #random | Public Channel |  | No | 3 | C04NRHWDQAZ |
| #booked-meetings | Private Channel |  | No | 14 | C04PJAFVAG0 |
| #editing | Private Channel |  | No | 33 | C05Q89GMT1U |
| #creditcard | Public Channel |  | No | 1 | C077YAWVBS7 |
| #wins | Public Channel |  | No | 0 | C07ABD1C37F |
| #terrahealth-pipeline | Private Channel | Yes (shared externally) | No | 0 | C07KBBQT2TU |
| #ecompro-pipeline | Private Channel |  | No | 1 | C07LUDQHRRA |
| #automations | Private Channel |  | No | 0 | C07UL6BAG1Z |
| #editor-approval | Public Channel |  | No | 0 | C088V00JW20 |
| #nursebabes-aditor | Private Channel | Yes (shared externally) | No | 1 | C08JDCM5XJN |
| #oguz-virtual-assistance | Private Channel | Yes (shared externally) | No | 38 | C0979SEAT8A |
| #tanittabs-x-aditor | Private Channel | Yes (shared externally) | No | 0 | C099KKN3P4M |
| #alder-x-aditor | Private Channel | Yes (shared externally) | No | 2 | C099T0XV4RL |
| #freiheitmedia-x-aditor | Private Channel | Yes (shared externally) | No | 23 | C099U1Z2JSW |
| #scripts | Private Channel |  | No | 0 | C09BVS4E21J |
| #oguz-specialforces | Private Channel | Yes (shared externally) | No | 1 | C09DTFC0KK2 |
| #card-feedback | Public Channel |  | No | 12 | C09EQDQQBDY |
| #matter-x-aditor | Private Channel |  | No | 0 | C09HEPR72UF |
| #velantra-pipeline | Private Channel |  | No | 0 | C09J8GGJQTV |
| #proofbrothers-x-aditor | Private Channel |  | No | 4 | C09L6Q7R3R8 |
| #adelira-x-aditor | Private Channel | Yes (shared externally) | No | 0 | C09LY79MMNE |
| #proofbrother-pipeline | Private Channel |  | No | 0 | C09MZJLV944 |
| #can-we-do-300-ads-i-need-to-know | Private Channel | Yes (shared externally) | No | 0 | C09N7CRQGFQ |
| #beinfit-x-aditor | Private Channel | Yes (shared externally) | No | 0 | C09NTATFAMB |
| #purevianaturals-x-aditor | Private Channel |  | No | 0 | C09UK7H2T7A |
| #purevianaturals-pipeline | Private Channel |  | No | 4 | C09UW408Q4Q |
| #newbies | Private Channel |  | No | 0 | C09V3KU7G77 |
| #breakoutlab-x-aditor | Public Channel | Yes (shared externally) | No | 3 | C09VD0MAUKY |
| #douxds-x-aditor | Private Channel | Yes (shared externally) | No | 4 | C0A0P8V1V6D |
| #phycohealth-x-aditor | Public Channel | Yes (shared externally) | No | 0 | C0A0SRC6TS7 |
| #phycohealth-pipeline | Private Channel |  | No | 0 | C0A1NRDAD25 |
| #utilisesocial-x-aditor | Public Channel | Yes (shared externally) | No | 0 | C0A1UR837BN |
| #breakoutlab-pipeline | Private Channel |  | No | 0 | C0A23PE3P1S |
| #utilisesocial-pipeline | Private Channel |  | No | 0 | C0A285N102E |
| #aditor-office | Private Channel |  | No | 6 | C0A2UCZU1S7 |
| #nuver-x-aditor | Private Channel |  | No | 0 | C0A3LBE9NJK |
| #syxgott-parfum-x-aditor | Public Channel | Yes (shared externally) | No | 2 | C0A3Z6MV34Z |
| #syxgott-pipeline | Private Channel |  | No | 0 | C0A4H484Q9Y |
| #305-care-pipeline | Private Channel |  | No | 0 | C0A4LLFTSCT |
| #gotyu-x-aditor | Private Channel | Yes (shared externally) | No | 0 | C0A5771N7RU |
| #305-care-x-aditor | Public Channel | Yes (shared externally) | No | 0 | C0A57J8NUN4 |
| #jello-x-aditor | Private Channel | Yes (shared externally) | No | 0 | C0A5DBYK72P |
| #trimxr-pipeline | Private Channel |  | No | 0 | C0A5VR97C2J |
| #mysweetsmile-ltd-x-aditor | Public Channel |  | No | 0 | C0A62E3G5KJ |
| #trimrx-x-aditor | Private Channel | Yes (shared externally) | No | 0 | C0A6DV9LU0Y |
| #skinbro-x-aditor | Private Channel | Yes (shared externally) | No | 0 | C0A6T6VEX8Q |
| #gracen-x-aditor | Private Channel | Yes (shared externally) | No | 7 | C0A7FM6PTT8 |
| #buchmann-x-aditor | Private Channel | Yes (shared externally) | No | 4 | C0A88GW1XK5 |
| #oliviamorasch-x-aditor | Private Channel | Yes (shared externally) | No | 10 | C0A8AGNU5B9 |
| #script-to-ugc-video | Public Channel |  | No | 0 | C0A8HQCMTU7 |
| #buchmann-pipeline | Private Channel |  | No | 0 | C0A8LT6D7TQ |
| #oliviamorasch-x-pipeline | Private Channel |  | No | 0 | C0A8S08FDEE |
| #shaperepublicgmbh-x-aditor | Private Channel | Yes (shared externally) | No | 0 | C0ABBTEGAPJ |
| #cuppings-x-pipeline | Private Channel |  | No | 0 | C0ABGTUT2A1 |
| #cuppings-x-aditor | Private Channel |  | No | 0 | C0ABLAPA6LA |
| #shaperepublic-x-aditor | Private Channel | Yes (shared externally) | No | 0 | C0ABZ4JE4JC |
| #gracen-x-pipeline | Private Channel |  | No | 0 | C0AD0U37ZMF |
| #assets-and-feedbacks | Private Channel |  | No | 2 | C0AE7G22CN5 |
| #vitalgrowth-x-pipeline | Private Channel |  | No | 0 | C0AEKQX0GTY |
| #metafitpharmasolutionsllc-x-aditor | Private Channel |  | No | 0 | C0AET80937F |
| #metafitpharmasolutionsllc-x-pipeline | Private Channel |  | No | 0 | C0AET81ME85 |
| #vitalgrowth-x-aditor | Private Channel |  | No | 0 | C0AF0Q78389 |
| #erste-hilfe-kinder-kurs | Private Channel |  | No | 0 | C0AF8LMCHKK |
| #2fa-playermail | Private Channel |  | No | 0 | C0AFSCB2NP6 |
| #trynovia-x-aditor | Private Channel | Yes (shared externally) | No | 0 | C0AG826GVUY |
| #unclaimed-cards | Public Channel |  | No | 0 | C0AHM9PLUSD |
| #sultanofstyle-x-aditor | Private Channel | Yes (shared externally) | No | 0 | C0AKZR24MSP |
| #sultanofstyle-pipeline | Private Channel |  | No | 0 | C0AL69ETZ4J |
| #terratherapy-x-aditor | Private Channel | Yes (shared externally) | No | 0 | C0AM4KTHXB8 |
| #novaliv-x-aditor | Private Channel | Yes (shared externally) | No | 0 | C0AMBG53NCW |
| #abdullah-pipeline | Private Channel |  | No | 0 | C0APG34A3S6 |
| #bug-catchers | Public Channel |  | No | 0 | C0APU504SUT |
| #inspo | Public Channel |  | No | 0 | C0AR859UBSM |
| #denny-pipeline | Private Channel |  | No | 0 | C0ASVNWUAAV |
| #forwardhealthgmbh-x-pipeline | Private Channel |  | No | 0 | C0ATC3EKCMD |
| #forwardhealthgmbh-x-aditor | Private Channel | Yes (shared externally) | No | 0 | C0ATTALCPM0 |
| #vibecoding-accountability | Private Channel |  | No | 3 | C0AUDQ97XS8 |
| #dispatch-actions | Private Channel |  | No | 0 | C0B12NE2Y8M |
| #mynd-x-aditor | Private Channel | Yes (shared externally) | No | 0 | C0B17RYQM1T |
| #mynd-pipeline | Private Channel |  | No | 0 | C0B1Q59LWF3 |
| #abdullah-x-aditor | Private Channel | Yes (shared externally) | No | 6 | C0B25E4BS74 |
| #hellonancy-x-aditor | Private Channel | Yes (shared externally) | No | 0 | C0B5Z8WQY2W |
| #asset-agent | Private Channel |  | No | 0 | C0B6958UY04 |
| #carebloom-x-aditor | Private Channel | Yes (shared externally) | No | 0 | C0B753MS7HR |
| #carebloom-x-pipeline | Private Channel |  | No | 0 | C0B7BETQTNW |
| #content-pipeline | Private Channel | Yes (shared externally) | No | 6 | C0B83US52FJ |
| #freiheit-pipeline | Private Channel |  | No | 0 | C0B8GSCMRQW |
| #book-club | Private Channel |  | No | 0 | C0BBU7ZM8A3 |
| #fabiobar-x-aditor | Private Channel | Yes (shared externally) | No | 2 | C0BCYUYU0S3 |
| #fabiobar-pipeline | Private Channel |  | No | 0 | C0BDB1PE3JR |
| #format-swipe-inbox | Private Channel |  | No | 11 | C0BJC1D3FU2 |
| #audibenegmbh-x-aditor | Private Channel | Yes (shared externally) | No | 0 | C0BKG8T1QJJ |
| #audibenegmbh-pipeline | Private Channel |  | No | 0 | C0BKMUZ8TQU |
| #dailybiolabs-pipeline | Private Channel |  | No | 0 | C0BPH12AHU6 |
| #payroll-cycle | Private Channel |  | No | 0 | C0BQJBS6BQC |
| #agelessrx-x-aditor | Private Channel | Yes (shared externally) | No | 0 | C0BRTB5914M |
| #agelessrx-pipeline | Private Channel |  | No | 0 | C0BRV8YNNSJ |
| #insta-squad | Private Channel |  | No | 1 | C0BSA6LM6EP |
| #adlingo-news | Private Channel |  | No | 0 | C0BU5NZ2J0H |
| #bynoria-pipeline | Private Channel |  | No | 0 | C0C08MN2F1R |
| #bynoria-x-aditor | Private Channel |  | No | 0 | C0C0AF0UQ5T |
| #buchmann-techdepartment | Private Channel | Yes (shared externally) | No | 0 | C0C11JEQ45A |
| #rugsak-x-aditor | Private Channel |  | No | 0 | C0C1SQW092B |
| #finance-shadow | Private Channel |  | No | 0 | C0C2WQTK2KY |
| #finance | Public Channel |  | No | 0 | C0C2YHKSGMQ |
| #futter-vergleich-pipeline | Private Channel |  | No | 0 | C0C3CQBFNR2 |
| #futter-vergleich-x-aditor | Private Channel | Yes (shared externally) | No | 0 | C0C43FJPE0G |
| #liebscherbrachtschmerzfreigmbh-x-aditor | Private Channel | Yes (shared externally) | No | 0 | C0C48864ZM1 |
| #liebscherbrachtschmerzfreigmbh-pipeline | Private Channel |  | No | 0 | C0C4886CD0B |
| #mentor-relations | Private Channel |  | No | 0 | C0C7E6UK7H7 |
| #gen-agent-maxxing | Private Channel |  | No | 0 | C0CFME8J9GV |
| #adktradingfze-pipeline | Private Channel |  | No | 0 | C0CFX92FDKR |
| #adktradingfze-x-aditor | Private Channel | Yes (shared externally) | No | 0 | C0CGAM5H294 |
| #glow25 | Private Channel | Yes (shared externally) | No | 3 | C071VCDDRMX |
| #vedanaturals-creativepipeline | Private Channel | Yes (shared externally) | No | 17 | C07CSJJDMP0 |
| #plants-are-purple | Public Channel | Yes (shared externally) | No | 0 | C07G80MQ4GH |
| #aditor-icon | Private Channel | Yes (shared externally) | No | 0 | C08CL3QRV28 |
| #vitalvac_pipeline | Private Channel | Yes (shared externally) | No | 5 | C08HHAM88DB |
| #aai-aditorai | Private Channel | Yes (shared externally) | No | 32 | C08JUKWE49F |
| #ext-aditor-captions | Private Channel | Yes (shared externally) | No | 0 | C099VV1EU8Z |
| #28pilates-aditor-ads | Private Channel | Yes (shared externally) | No | 11 | C09FFKKLJUU |
| #veloura-x-aditor | Private Channel | Yes (shared externally) | No | 1 | C09RA094X6J |
| #lior-creatives | Private Channel | Yes (shared externally) | No | 0 | C0A68H7KMF0 |
| #aditor-mammaly | Private Channel | Yes (shared externally) | No | 2 | C0ABUCE5T34 |
| #rippl-aditor | Private Channel | Yes (shared externally) | No | 0 | C0B781F0EET |
| #lvrg-x-aditor | Private Channel | Yes (shared externally) | No | 0 | C0B9DLSRRJM |
| #emily-bass | Private Channel |  | Yes | 0 | C05ERU95JQM |
| #crypto-invest-club | Private Channel |  | Yes | 0 | C05F6PT2J9F |
| #mike-jones | Private Channel |  | Yes | 0 | C05FUCTQ5DF |
| #joeyfromcic | Private Channel |  | Yes | 0 | C0651MDUMM4 |
| #joey-editing | Private Channel |  | Yes | 0 | C06B5VDHFT7 |
| #product | Private Channel |  | Yes | 0 | C07NYGCJH7B |
| #best-nurse-ever-pipeline | Private Channel |  | Yes | 2 | C07QDGXTRNG |
| #novasabers-creatives | Private Channel |  | Yes | 0 | C07T76C8E06 |
| #parrot-ai | Private Channel |  | Yes | 0 | C0890LW4EAW |
| #parrot-ai8444 | Private Channel |  | Yes | 2 | C08FWC2G87P |
| #nursebabes-pipeline | Private Channel |  | Yes | 0 | C08JZ7SN33J |
| #bawldy-pipeline | Private Channel |  | Yes | 10 | C096P1LE7FE |
| #levide-pipeline | Private Channel |  | Yes | 11 | C0996HCCP4P |
| #korabeta | Private Channel |  | Yes | 0 | C09A65E9YKS |
| #source-werbeartikel | Private Channel |  | Yes | 15 | C09ETJQE96G |
| #noaré-x-aditor | Private Channel |  | Yes | 0 | C09GP7VMYCA |
| #solara-x-aditor | Private Channel |  | Yes | 2 | C09H5Q1UQK0 |
| #alohaclub-x-aditor | Private Channel |  | Yes | 3 | C09JF41UY8L |
| #riskeys-x-aditor | Private Channel |  | Yes | 0 | C09LMENKYAX |
| #300ads-study | Private Channel |  | Yes | 0 | C09MU0JPXB9 |
| #28pilates-pipeline | Private Channel |  | Yes | 0 | C09UEMSTFBK |
| #123455678999 | Private Channel |  | Yes | 0 | C0A2TLARTRP |
| #55555555555 | Private Channel |  | Yes | 0 | C0A38MSAXGX |
| #12345678 | Private Channel |  | Yes | 0 | C0A3DM9B6KE |
| #123456788 | Private Channel |  | Yes | 0 | C0A3MLDML2C |
| #12345555555 | Private Channel |  | Yes | 0 | C0A3TNKPVGU |
| #source-pipeline | Private Channel |  | Yes | 0 | C0A42N0673N |
| #zippitbv-x-aditor | Private Channel |  | Yes | 0 | C0A7CAJRM1V |
| #zippitbv-x-aditor | Private Channel |  | Yes | 0 | C0A7TPE4VFC |
| #aditor-icon-service | Private Channel |  | Yes | 0 | C0AB32WJCJD |
| #cuppings-x-aditor | Private Channel |  | Yes | 0 | C0AB4T3DJ0P |
| #kosolutionslimited-x-pipeline | Private Channel |  | Yes | 0 | C0AEA103H45 |
| #mammalypeturogmbh-x-pipeline | Private Channel |  | Yes | 0 | C0AEK5QCB9N |
| #mammalypeturogmbh-x-aditor | Private Channel |  | Yes | 0 | C0AEK5QS8P2 |
| #kosolutionslimited-x-aditor | Private Channel |  | Yes | 0 | C0AF7MUQSF2 |
| #trynovia-x-pipeline | Private Channel |  | Yes | 0 | C0AFBMFB5JS |
| #peaqskin-pipeline | Private Channel |  | Yes | 1 | C0AHEV9D82H |
| #kellergesundheitspflege-pipeline | Private Channel |  | Yes | 0 | C0AUJC1LNG3 |
| #kellergesundheitspflege-x-aditor | Private Channel |  | Yes | 0 | C0AV3L6GKBK |
| #smartengineeredgmbhcokg-pipeline | Private Channel |  | Yes | 0 | C0B920T65FT |
| #smartengineeredgmbhcokg-x-aditor | Private Channel |  | Yes | 1 | C0B920TKKG9 |
| #sassysaintsbv-x-aditor | Private Channel |  | Yes | 0 | C0B9MDGLX7T |
| #sassysaintsbv-pipeline | Private Channel |  | Yes | 0 | C0B9P6X5EBW |
| #raindrop-x-aditor | Private Channel |  | Yes | 1 | C0BJ3NP0ZQV |
| #raindrop-pipeline | Private Channel |  | Yes | 0 | C0BJ71ZHJ2W |
| #dailybiolabs-x-aditor | Private Channel |  | Yes | 1 | C0BPFCXNU13 |
| #bingdu-x-aditor | Private Channel |  | Yes | 0 | C0BQ7CGSQAJ |
| #creative-saas-dev | Private Channel |  | Yes | 0 | C0C48Q67AKE |

DMs: searched via the same workspace-wide queries (types included `im,mpim`). DMs that produced ads are in the index (`source_ref` is the Slack permalink). Remaining DMs: 0 ads in those search hits. Full 1:1 history of every DM was **not** dumped.

### Google Drive (user-Google-drive, Alan’s account)

Method: `search(query=inspo)`, `search(query=swipe)`, `search(query="referenz OR beispiel OR inspiration")`, `search(query=inspo, mimeType=folder)`, `search_files` for Google Docs with `fullText contains 'inspo'` (first 50 docs, more pages exist). URLs taken from file names and Doc snippets. `.prproj` editor projects excluded. Folder **contents** were not fully listed this pass (many folders returned `readable: false`).

| Item | Ads found | Method / notes | URL |
|---|---:|---|---|
| search query=inspo (all pages, complete) + search query=swipe (all pages, complete) | 363 | user-Google-drive search(query=inspo, pageSize=50) pages 1–9 complete; search(query=swipe) pages 1–12 complete. Media fi |  |
| Inspo_3_Friends_New | 4 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| Social_Savannah | 4 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| Aditor_House_Statics | 15 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| LARQ | 10 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| Static_Inspo | 25 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| douxds_inspo | 3 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| Vibit | 3 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| Lions_Mane | 3 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| Fresh_Podcasting | 4 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| _INSPO_1ZDAlhE | 0 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| _INSPO_1VDTiVZ | 0 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| _INSPO_1VDTiVZ | 0 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| Aditor_Ad_Inspo | 18 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| Ryze | 3 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| Moft_V1 | 3 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| Simeon_Panda | 4 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| Best_Performers | 8 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| Ultra_Cleanse_Douxds | 4 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| Moft | 3 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| Inspo_ProductGallery | 3 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| Korean_Skincare | 3 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| Zima_Uq9Q | 3 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| Zima_Pl3K | 3 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| Inspo_3_Friends | 4 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| _INSPO_179PavTd | 0 | user-Google-drive list_folder (pageSize=200). readable:false on search was a search flag — list_folder succeeded for all |  |
| QUELLE.md in three _INSPO production-strip folders (Denis) | 3 | user-Google-drive read_file on QUELLE.md. Each folder is one source ad; STREIFEN frames are cuts of that ad, not separat |  |
| docs_agelessrx_ugc.txt | 11 | user-Google-drive read_file (full text). |  |
| docs_insurance_swipe.txt | 0 | user-Google-drive read_file (full text). |  |
| Google Docs: fullText inspo (search() pages 1–3 complete, 110 docs) + inspiration (pages 1–3 complete) + referenz/beispiel/swipe (7 pages / 350 docs; further pages are almost all Gemini meeting notes, snippets only on top 3 per page) | 15 | search_files / search with snippetVerbosity=DETAILED (top 3 snippets/page) plus two full read_file calls on titled inspo |  |

### Local CS-repo + production media already on the box

| Item | Ads found | Method |
|---|---:|---|
| brands/28pilates/work (packs 001–002 + brand.md) | 8 | Folded known inspo trio and candidates already documented in the CS repo pack, with source_refs from that pack. |
| aditor/production/dailybiolabs dbl-009 + dbl-010 swipe mp4s | 2 | Folded local swipe files already used in CS repo scripts, with work-file source_refs. |
| gracen-week/*.mp4 (card70, card71, fabulous, inspo-92..96) | 8 | Folded local Gracen inspo files referenced in CS repo work scripts. |
| aditor/production/vital-growth/_intake/inspo (fb.watch videos + keyframes) | 3 | Folded intake inspo-meta.json and already-downloaded mp4s. |
| aditor/production/_scratch/ig-dnl/inspo.mp4 (IG DNL-AzDMz3F, Levide) | 1 | Folded already-downloaded IG reel and yt-dlp info.json. |
| brands/vitalvac/work (Reference A/B/C) | 3 | Folded named references from CS scripts. No URLs present in those files — left INCOMPLETE, not invented. |


### Breakoutlab — Milanote board + Drive folder (2026-11-12 18:10 JST)

Client-requested swipe library, read-only, no login, no requests to the client.

**Milanote public share** [`https://app.milanote.com/1UZVip1eSk99dG/ads-swipe-file`](https://app.milanote.com/1UZVip1eSk99dG/ads-swipe-file) (also linked from Trello card B14V2 / SW-0317 with `?p=2iUGKYGWGdQ`): **partially readable**.

- Anonymous curl of the share URL returns HTTP 200 and the HTML shell with `<title>Ads Swipe File</title>` (og:url `https://app.milanote.com/1UZVip1eSk99dG`). The board is a JS app (`static.milanote.com/main-…-modern.js`); card/image/video content is **not** in the HTML.
- Public JSON exists and answers without a login cookie: `GET https://app.milanote.com/api/boards/1UZVip1eSk99dG` and `GET https://app.milanote.com/api/elements?ids=1UZVip1eSk99dG`. Both return only **three SKELETON** ancestor elements (`1UZVip1eSk99dG`, parent `1TIaRl1HZXQe3i`, root `1PR1kO1sgpyC6e`) with `"childrenReturned": false`. No CARD / LINK / IMAGE / FILE elements, no media URLs, no titles. The ACL public key `p_USymUMDzHgIZcQ` and the pin `p=2iUGKYGWGdQ` do not unlock children. A raw curl of the HTML sets **no cookies** (AWS WAF `challenge.compact.js` is on the page). POST `/api/boards` returns the same HTML shell.
- **Ads found on the board: unknown (0 extractable).** No new Milanote rows were added. SW-0317 stays as the board URL (INCOMPLETE).
- **To finish this in a browser** (no Milanote account should be required if the share is public; if a login wall appears, stop — do not ask the client for access):
  1. Open `https://app.milanote.com/1UZVip1eSk99dG/ads-swipe-file` (and/or with `?p=2iUGKYGWGdQ`) in a normal browser. Wait until cards/images actually render (WAF/recaptcha will complete in the browser).
  2. DevTools → Network → filter `api/boards` (and `api/elements`). The useful response is JSON with `"childrenReturned": true` **or** a large `elements` object whose `elementType` values include CARD, LINK, IMAGE, FILE — not only SKELETON. Save that response as `milanote_boards.json` (right-click → Save).
  3. Optionally also save `media-service` / `media.milanote.com` requests (those are the actual file URLs).
  4. Hand the JSON back; rows can then be added (`client=breakoutlab`, `source_type=milanote`, `source_ref` = the board URL, one row per unique ad URL, same taxonomy, UNCLEAR when thin).

**Google Drive folder** [`1txQuZuIBy2Hqc8mZT3OGFwNOnBFllNyP`](https://drive.google.com/drive/folders/1txQuZuIBy2Hqc8mZT3OGFwNOnBFllNyP) (from SW-0316): **fully readable** via the Drive connector (`list_folder`). Four subfolders:

| Subfolder | What was in it | Indexed as ads | Skipped (not ads) |
|---|---|---:|---|
| Batch 11 \| itsashleyyw | 9 videos (raw / clean / Edited/) + before.JPG + after.JPG | 11 | — |
| Batch 9 \| GabbyUGC | 3 videos + 2 supporting clips | 3 | Additional Clips_.mov, Extra B Roll.mov (B-roll, same rule as STREIFEN: supporting footage, not a separate ad) |
| Elle Anderson \| UGC | 3 videos | 3 | — |
| Feb 24 Brittany | 6 videos; empty `@Clearskin` subfolder | 6 | `@Clearskin` (0 files) |

**23 new rows** (SW-2515–SW-2537), all `client=breakoutlab`, `source_type=drive`, `source_ref` = the folder URL, deduped by Drive file id (none were already in the index). Public `uc?export=download` worked (virus-scan confirm form for files ≳100MB). **23/23 OK with frames.** 0 INCOMPLETE, 0 DEAD in this batch. Videos gitignored; frames committed. Existing IDs SW-0001–SW-2514 were not changed. SW-0316 (TikTok profile `@trybreakoutlab`, which mentioned this folder in its why-text) was left as-is.

Concept split for all **breakoutlab** rows (n=28, case-insensitive, including the 5 pre-existing): UGC testimonial (20), UNCLEAR (4), before/after (2), claymation/animation (1), podcast clip (1).

## First-pass limits / blockers

- Trello: unchanged from v0 (133/133 boards, 0 errors). Existing Player token, GET only.
- Slack pass 2 finished workspace-wide pagination, including `instagram` and `instagram.com` keyword searches (see Slack section). Full 1:1 DM history still not dumped; DMs covered via the same searches.
- Drive pass 2: inspo file search complete (9 pages); swipe file search complete (12 pages); all 21 inspo-named folders + 2 subfolders listed via list_folder (search’s readable:false was not an ACL block). Docs: inspo via search() complete (110 docs); inspiration complete; referenz/beispiel/swipe 7 pages (350 docs) — further pages are almost entirely Gemini meeting notes (snippets only on top 3/page). Two titled inspo docs fully read (AgelessRX UGC Editing Inspo, Insurance Swipe Video Copy).
- QUELLE.md in three _INSPO strip folders named the original ads (two Atria CDN mp4s, one Meta Ad Library). STREIFEN_*/KONTAKT_* jpgs are cuts of those ads and are not separate index rows.
- Known Slack ACL: F0AB2Q03ANS in #28pilates-aditor-ads still INCOMPLETE; no workaround.
- No cookies / no logins. Videos gitignored; frames committed. No writes to Trello, Slack, or Airtable. No messages to clients or editors.

## Harvest pass 2 resume (2026-11-12 18:11–18:32 JST)

Same rules: no cookies, no logins, no Trello/Slack/Airtable writes, no messages to clients or editors, existing IDs not renumbered. The separate Milanote browser pass was left alone (`/workspace/swipes-harvest/milanote-breakoutlab.json` was not touched).

- **IG merge:** 104 new unique URLs (SW-2538–SW-2641) from Slack `instagram` / `instagram.com` pages 16–20 and the `before:2024-06-06` date window. 68 of those are Instagram profile URLs (not a single ad). 21 of 104 downloaded and framed without login (public IG reels/posts); the rest are INCOMPLETE (profiles, Meta Ad Library, IG login, TikTok IP block, yt-dlp timeout).
- **Download+frames on the 820 pass-2 rows (SW-1695–SW-2514):** public Drive `uc?export=download` (images always; videos ≤80 MB, including virus-scan confirm) + direct HTTP (two Atria CDN mp4s, SW-2472 and SW-2473, both OK) + yt-dlp without cookies. **332 OK with frames** in this window (after dropping 3 false OKs where yt-dlp had fetched a random video from a YouTube *channel* URL — SW-2275 `@alanoderso/videos`, SW-2317 `@alandenkt`, SW-2338 `@sebb` — those are INCOMPLETE: channel URL, not a single ad). **8 DEAD** (YouTube account terminated or “This video is not available”). 71 Drive files returned Google sign-in HTML (not publicly downloadable; 49 of those are images ≤10 MB that Alan’s Drive connector could theoretically fetch later). 96 files skipped as larger than the 80 MB cap (the known Drive corpus in this window is ~108 GB; the largest is 11.27 GB).
- **Concept retag:** only rows that newly had frames. Text tags already present (e.g. “Aditor House Statics”) were left in place. 130 new visual tags from contact sheets; 180 newly-framed rows stayed UNCLEAR after the frames were looked at.
- Videos are gitignored; frames are committed. New IDs start at SW-2538 (max at merge time was SW-2537). The 49 private Drive images mentioned below were fetched in the data-quality pass.

## Data-quality pass (2026-11-12 18:36–18:56 JST)

Same rules: no cookies, no logins, no Trello/Slack/Airtable writes, no messages to clients or editors, existing IDs not renumbered, `milanote-breakoutlab.json` not touched.

1. **Client attribution** — re-derived as described above. 1,148 rows are `client=UNKNOWN`. Top-5 volume is now real client brands (Levide, Bawldy, Veda Naturals, EcomPro GmbH, Douxds).
2. **First-pass download retry** (the 1,031 SW-0001–1694 rows that were “not downloaded this pass”). Same no-login downloaders (`yt-dlp` without cookies, public Drive `uc?export=download`, direct HTTP). **408 newly OK with frames** in this window (public Instagram, Facebook, and Drive that the first pass had left pending). The leftover “not downloaded this pass” count is now **0**. Instagram “This content isn’t available to everyone / certain audiences” (16) is **INCOMPLETE**, not DEAD — that’s an audience restriction, not a confirmed deletion. YouTube “Video unavailable” (4, same treatment as SW-0277) is also INCOMPLETE. “This video is not available” / account terminated stays DEAD (11 remaining, all YouTube).
3. **49 Drive images ≤10 MB** that had returned Google sign-in HTML were fetched via Alan’s already-connected Drive connector (`cursor` `DownloadFile` / `user-Google-drive`). All 49 landed, were framed, and were concept-tagged (designed stills such as VitalVac, Us-vs-Them GG Creme, Nail Core Pen, Bleame, Harry’s, etc.; tool/brief screenshots stayed UNCLEAR). One further private image, SW-1805 “Kopie von 3.png” at 12.7 MB, is over the 10 MB connector cap and stays INCOMPLETE. Remaining Drive sign-in rows are videos, not images.

### Remaining INCOMPLETE by reason (n=1,543)

**Login / ACL needed, by platform:**

| Reason | n |
|---|---:|
| Meta Ad Library (no public file) | 223 |
| Atria (app, no login) | 122 |
| MagicBrief | 88 |
| Foreplay | 65 |
| Instagram (yt-dlp needs login/cookies) | 52 |
| Drive Google sign-in (private file, mostly remaining videos) | 29 |
| Instagram audience-restricted (“isn’t available to everyone”; not confirmed deleted) | 16 |
| Frame.io | 17 |
| Facebook (yt-dlp login or business login) | 12 |
| X | 11 |
| hookd | 11 |
| swipekit | 10 |
| Dropbox | 8 |
| topads | 4 |
| milanote | 1 |
| Other yt-dlp cookie/login walls (incl. leftover YouTube bot-check and similar) | ~233 |

**Not a single downloadable ad / not retried as a file:**

| Reason | n |
|---|---:|
| Drive folder (not a single file) or inspo folder not fully enumerated | 135 |
| Instagram profile URL (not a single ad; no login to expand) | 121 |
| YouTube channel URL (not a single ad) | 3 |
| Named reference only; no original URL | 3 |

**Other:**

| Reason | n |
|---|---:|
| File larger than 80 MB cap | 113 |
| yt-dlp failed / unsupported URL (Facebook parse, TikTok, other) | 193 |
| yt-dlp timeout | 24 |
| Drive HTML wall / virus-scan confirm | 18 |
| Drive download failed (curl 0) | 9 |
| Slack file (ACL / `file_not_found`; including known F0AB2Q03ANS) | 8 |
| Audio file, not a video/static ad | 5 |
| YouTube “Video unavailable” (not confirmed deleted; same as SW-0277) | 4 |
| Downloaded but no frames extracted | 2 |
| Instagram story expired, malformed Facebook URL, SSL, yt-dlp non-video output, other one-offs | remainder |

## Cache + merged database (2026-11-16 15:41–17:05 JST)

- **Database:** Airtable table "Inspo Library" in the Aditor base: https://airtable.com/appP65kN7D9LjbXb0/tblYp3jm9hBQnOf9p. It has 2689 records, one per swipe_id. The fields are swipe_id, client, source_type, original_url, cached_file_link, thumbnail, concept_primary, concept_secondary, status, date and notes. `swipes/inspo_library.csv` holds the same rows.
- **Drive cache:** "Aditor Inspo Library/<client-slug>/<swipe_id>.<ext>" (root folder `1IaVkvk04v5yo-iPhBWDT7m1gZyPSowfH`). It holds 1209 files totalling 15.42 GB.
  - 15 videos were over the 100 MB connector upload limit. Drive holds an H.264 re-encode of each (≤95 MB); the originals stay local only.
- **Per-row archive:** `swipes/<client>/<id>/meta.json` covers all 2689 rows. It holds the URL, fetched_at (JST), HTTP status, final URL and content type. It also holds the yt-dlp title, uploader, duration and upload date when yt-dlp returned them, plus the local file sha1 and the Drive file id/link.
- **Status:**

  | Status | Rows | Meaning |
  |---|---|---|
  | CACHED | 1209 | file in Drive |
  | LOGIN_WALL | 944 | Meta Ad Library, Atria, MagicBrief, Foreplay, Frame.io, Hookd, Swipekit, TopAds, Trendtrack, Google sign-in/ACL, YouTube/IG/FB bot or cookie checks |
  | LINK_ONLY | 526 | profile, folder or channel URLs, unsupported URLs, timeouts, files over the cap, audio-only, named references |
  | DEAD | 10 | removed or 404 |

- **Thumbnails:** frame 01.jpg from this public repo, fetched once by Airtable.
- **Milanote Breakoutlab board (SW-0317):** https://app.milanote.com/1UZVip1eSk99dG/ads-swipe-file?p=2iUGKYGWGdQ rendered logged out ("Read only") at 16:43 JST.
  - It has 50 cards: 48 videos and 2 text cards. The card list is in `swipes/breakoutlab/SW-0317/milanote-board.json`.
  - All 48 media.milanote.com files were fetched with plain curl (HTTP 200, no cookies) and added as **SW-2642–SW-2689**, totalling 562 MB.
  - Each row has client Breakoutlab, source_type milanote, and the same sender and date as SW-0317. The card title is in why_client_sent_it/notes.
  - Concepts are tagged only where the title or frames make the concept clear (17 rows); the other 31 are UNCLEAR.
  - The board author's disclaimer card says they did not make or run these ads and that there is no performance data.

## What is not in this library


- Our own deliverables (`feedback.aditor.ai`, `cdn.gen.aditor.ai`).
- Generic Google Drive attachments on Trello cards that are not named or described as inspo/swipe/referenz/beispiel.
- Premiere `.prproj` project files.
- Product-shop URLs and other non-ad links that happened to sit on a card.

---

# Swipes — Winning Ad Breakdowns (how to write a breakdown)

The files `_template.md` and (when added) `001-brand-descriptor.md` are **written breakdowns** of winning ads — transcript, structure, psychology, replication notes. They are a different artifact from the harvested media library above.

## How to Break Down a Swipe

Every swipe file follows this exact structure:

### 1. SOURCE
- Platform (Meta, TikTok, YouTube, etc.)
- Brand / advertiser name
- URL or ad library link (if available)
- Estimated performance signals (high spend, long-running, many variations = winner)

### 2. TRANSCRIPT
Full word-for-word transcript. Include:
- `[VISUAL: description]` tags for key visual moments
- `[MUSIC: mood shift]` for audio changes
- `[TEXT ON SCREEN: exact text]` for supers/overlays
- Timestamps if available

### 3. STRUCTURE ANALYSIS
Break the ad into its functional sections:
- **Hook** (0-3s) — What stops the scroll? Which hook type?
- **Problem/Pain** — How do they frame the problem?
- **Mechanism** — What's the unique mechanism or "new way"?
- **Proof** — What evidence do they use? (social proof, demo, authority, data)
- **Product Reveal** — When and how do they introduce the product?
- **CTA** — What's the call to action? Direction + urgency + value?

Note the **pacing** — how long is each section? Where are the cuts?

### 4. SALES PSYCHOLOGY ANALYSIS
For each section, explain the underlying mechanism in copywriting terms:

- **Attention device** — Pattern interrupt? Identity call-out? Curiosity gap?
- **Emotional state management** — What emotion are they building? Hope? Fear? Frustration? Relief?
- **Belief building** — How do they overcome skepticism? New mechanism? Social proof stacking? Authority transfer?
- **Open/closed loops** — Where do they create unanswered questions? When do they resolve them?
- **Objection handling** — Which objections do they preempt? How?
- **Persuasion triggers** — Scarcity? Social proof? Authority? Reciprocity? Contrast? Loss aversion?
- **Identity play** — Do they make the viewer see themselves in the ad? How?

### 5. REPLICATION NOTES
- What's the transferable principle? (not brand-specific)
- Which of our brands could use this structure?
- What would need to change to adapt it?

---

## File Naming

```
[NUMBER]-[BRAND]-[DESCRIPTOR].md

Examples:
001-huel-morning-routine-tiktok.md
002-ag1-doctor-endorsement-meta.md
003-generic-glp1-fear-hook-tiktok.md
```

---

## What Makes a Good Swipe

✅ High-spend ads (running for weeks/months = proven winner)
✅ Ads with a structure we haven't used before
✅ Ads that made YOU stop scrolling
✅ Ads from adjacent industries we can cross-pollinate

❌ Ads that are just "well-produced" but generic
❌ Brand awareness ads (we do direct response)
❌ Ads we can't learn anything replicable from

