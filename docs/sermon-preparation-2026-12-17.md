# Five sermons — December 17, 2026

Status: approved and published on December 17, 2026. The five approved copies are live in [the sermon archive](https://catconnolly.com/writings/sermons/). All Saints uses the 8am version. December 20 remains excluded.

This is the next chronological batch after the September 27, 2026 sermon, “Turn and Live”, which was included in the previously approved October 15 batch.

## Recommended batch

| Sermon date | Proposed website title and local draft | Source Google Doc | Theme and selection notes |
| --- | --- | --- | --- |
| 2026-10-18 | [What Do People Say About You?](sermon-preparation-2026-12-17/post-what-do-people-say-about-you.md) | [Sermon October 18](https://docs.google.com/document/d/1Uko6UX7ijpgJI9FvcmM1Bh9xQb4putN6Lwz2K_jSJWA/edit?usp=drivesdk) | Our identity in God’s love, and the faith, hope, and kindness others experience through us. Previously unfinished at the last batch review; now complete through Amen. |
| 2026-10-25 | [Untameable Holiness](sermon-preparation-2026-12-17/post-untameable-holiness.md) | [Sermon October 25](https://docs.google.com/document/d/18EVazS6ULmDpzmd2tsW5gTh-hkzNjvkmjaEr2eQef7U/edit?usp=drivesdk) | God’s holiness takes shape in love of neighbour, generosity, mercy, and welcome. Follows naturally from October 18’s reflection on bearing God’s image. |
| 2026-11-01 | [We Are All Saints](sermon-preparation-2026-12-17/post-we-are-all-saints.md) | [Sermon Nov 1 We Are All Saints](https://docs.google.com/document/d/1g9eTcgTQqxW11tDUVgC2Ad5V8rA2f9C7EkQEIS7mnaA/edit?usp=drivesdk) | Ordinary, imperfect people grow into holiness together as the family of Christ. Use one parish version only. Recommended 8am version avoids the named baptism-candidate dialogue. Exclude the other parish version, the entire Southminster section, and appended prayers. |
| 2026-11-22 | [Freedom Under the King’s Rule](sermon-preparation-2026-12-17/post-freedom-under-the-kings-rule.md) | [Sermon Nov 22: Christ the King](https://docs.google.com/document/d/1IING_Rb0IRAlrul9RJnjdJmFmuxD7oF8X4fpOYQwqhE/edit?usp=drivesdk) | Christ’s loving rule frees us to become ourselves and seek our neighbours’ flourishing. Christ the King sermon. |
| 2026-12-13 | [Joy in the Broken City](sermon-preparation-2026-12-17/post-joy-in-the-broken-city.md) | [Sermon Dec 13 Advent 3](https://docs.google.com/document/d/1TypMkAh_uYrbLbkw9ob9LyTfbni6Sp-dT9P320ol41c/edit?usp=drivesdk) | Advent joy grows from God’s faithful presence and a community that carries grief and hope together. Source heading also includes “3rd Sunday of Advent”; retain that as occasion metadata in this preparation record. |

## Hold for later

December 20 remains deferred per the user’s publication instruction and is not included in this batch.

## Prepared material

- Five Markdown drafts use the existing sermon metadata, including the sermon date at noon UTC, category Sermons, title slug, permalink, and hidden opening excerpt.
- Wording, paragraph boundaries, bold and italic emphasis, and closing Amen are preserved from the selected source text. Bible references have been moved below Amen.
- All Saints uses the complete 8am parish version only. The first parish version, Southminster section, and appended intercessions are excluded.
- Original preparation drafts retain `published: false` under `docs/`, which is excluded by `_config.yml`. Approved copies are in `_writings/` with the matching image metadata and image below the references.
- Five original nature images were created with the built-in image generation tool. PNG originals are retained in `assets/images/writings/`; WebP versions have maximum dimension 1600, and centered archive thumbnails are 600 × 556. All five full images and thumbnail crops were visually inspected.
- Exact prompts and asset paths are recorded in [the image prompt record](sermon-image-prompts-2026-12-17.json). The image manifest has exactly five additions; all 119 existing mappings were preserved.
- Source IDs, URLs, revision IDs, references, dates, word counts, and variant choices are recorded in [the manifest](sermon-preparation-2026-12-17/manifest.json). Dates follow the source document titles and 2026 creation/edit metadata.

## Coverage and exclusions

The search covered accessible Drive sermon documents and all document-type files modified since September 27, including a cross-folder check and homily search. No additional new sermon candidates were identified beyond these five and the held December 20 draft. This is a review of the next chronological batch, not an audit of every historical unpublished sermon.

Southminster sermons, funeral/memorial homilies, duplicate service versions, already published sermons, essays, class notes, and administrative documents are excluded.

## Verification

Draft text was checked against both native Google Docs paragraphs and readable Drive text. All five matched. Selection boundaries and the reference-after-Amen convention were checked for every draft. A separate read-only review confirmed paragraph-for-paragraph fidelity, preserved bold and italic emphasis, the exclusion of Southminster and appended prayers, and unpublished draft placement outside the writings collection.

Fresh Google Docs reads before publication confirmed unchanged source revisions and the complete 8am All Saints selection. Independent review also confirmed that the publication copies differ from the approved drafts only in publication/image metadata and the appended images.

The production Jekyll build passed. Local preview configuration additionally excludes the pre-existing untracked `tmp/` directory; website configuration is unchanged. Browser checks passed for all five full sermon texts, emphasis, dates, references, and images; both archives contain each new sermon exactly once in date order (99 sermons and 125 total writings). All ten body-text search checks and twelve desktop/mobile layout checks passed, with no horizontal overflow, missing local resources, or page script errors. The writings landing page features Joy in the Broken City and Freedom Under the King’s Rule. Archive layout and mobile reading/reference/image placement were also visually reviewed. Detailed results and screenshots are retained under `.jekyll-cache/sermon-preparation-2026-12-17/`.

![The five sermon thumbnail crops](sermon-preparation-2026-12-17-images.jpg)

## Publication

Published in commit `070dd58` via [successful GitHub Pages deployment](https://github.com/catconnolly-bit/website/actions/runs/50117478654). Fresh browser checks against `https://catconnolly.com` passed for all five complete texts, emphasis, displayed dates, reference placement, loaded images, archive counts and order, all ten search checks, and the writings landing-page selections. No missing site resources or page script errors were detected. Live verification results are retained in `.jekyll-cache/sermon-preparation-2026-12-17/live-verification.json`.

The pre-existing user changes in `AGENTS.md` and untracked `tmp/` were preserved and excluded from both publication commits.
