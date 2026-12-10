# Scripture Seek Bibles

Extra Bible versions for the [Scripture Seek](https://play.google.com/store/apps/details?id=com.tanucam.scriptureseek) app. The app downloads a version only when someone picks it, then keeps it on the phone.

Every text here is either in the public domain or released under an open license that allows sharing, including in apps. No personal data is stored here.

Files are in `v1/` as JSON: `[book][chapter][verse]` text, 66 books in the usual Protestant order, numbered like the King James Version.

| File | Version | License | Source |
|---|---|---|---|
| en-web.json | World English Bible | Public domain | eBible.org |
| en-bsb.json | Berean Standard Bible | Public domain | eBible.org |
| en-asv.json | American Standard Version (1901) | Public domain | open-bibles |
| en-ylt.json | Young's Literal Translation | Public domain | eBible.org |
| en-darby.json | Darby Translation | Public domain | eBible.org |
| en-bbe.json | Bible in Basic English | Public domain | eBible.org |
| en-geneva.json | Geneva Bible 1599 | Public domain | eBible.org |
| en-webster.json | Noah Webster Bible | Public domain | eBible.org |
| en-fbv.json | Free Bible Version, © Jonathan Gallagher | CC BY-SA 4.0 | eBible.org |
| en-ulb.json | Unlocked Literal Bible, © 2017 Door43 World Missions Community | CC BY-SA 4.0 | eBible.org |
| fr-sbl.json | Sainte Bible libre pour le monde | Public domain | eBible.org |
| fr-ostervald.json | La Sainte Bible (Ostervald) | Public domain | eBible.org |
| fr-ncl.json | Bible de la Fraternité de Tibériade, © 2022 Fraternité de Tibériade | CC BY-SA 4.0 | eBible.org |
| es-blm.json | Santa Biblia libre para el mundo | Public domain | eBible.org |
| es-vbl.json | Versión Biblia Libre, © 2018–2020 Jonathan Gallagher y Shelly Barrios de Avila | CC BY-SA 4.0 | eBible.org |
| pt-livre.json | Bíblia Livre, © 2018 Diego Santos, Mario Sérgio e Marco Teles | CC BY 3.0 BR | eBible.org |
| de-elberfelder.json | Unrevidierte Elberfelder (Darby) | Public domain | eBible.org |
| de-textbibel.json | Textbibel von Kautzsch und Weizsäcker | Public domain | eBible.org |
| de-schlachter.json | Schlachter-Bibel 1951, © 1951 Genfer Bibelgesellschaft | CC BY 4.0 | eBible.org |
| sw-ulb.json | Biblia Takatifu (ULB), © 2019 Door43 World Missions Community | CC BY-SA 4.0 | eBible.org |
| tl-ulb.json | Banal na Bibliya (ULB), © 2018 Door43 World Missions Community | CC BY-SA 4.0 | eBible.org |
| hi-hcv.json | Biblica® Hindi Contemporary Version, © Biblica, Inc. | CC BY-SA 4.0 | eBible.org |
| zh-cuvt.json | 和合本 (Chinese Union Version, Traditional) | Public domain | open-bibles |
| vi-ovcb.json | Biblica® Kinh Thánh Hiện Đại, © 2015 Biblica, Inc. | CC BY-SA 4.0 | eBible.org |

Licenses: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), [CC BY 3.0 BR](https://creativecommons.org/licenses/by/3.0/br/). The texts were only converted to this file format; the wording is unchanged. Under CC BY-SA, these converted files are shared under the same license.

Sources: [eBible.org](https://ebible.org) (via the [BibleNLP eBible corpus](https://github.com/BibleNLP/ebible)) and [seven1m/open-bibles](https://github.com/seven1m/open-bibles).

## v1/notes — verse explanations and cross-references

One file per book (`0.json` = Genesis … `65.json` = Revelation), downloaded by the app the first time someone opens a note in that book.

- `n` — Jamieson-Fausset-Brown Bible Commentary (1871), public domain. From the CrossWire SWORD module "jfb" (via the SOTW historical-commentary-resources snapshots). `{chapter: [[firstVerse, lastVerse, html], …]}`
- `x` — Treasury of Scripture Knowledge cross-references, public domain (JustVerses.com edition). `{chapter: {verse: [[keyword, "book.chapter.verse …"], …]}}` with 0-based book numbers.

## tour/v1

Short walkthrough videos of the Scripture Seek app, one per app language (`en.mp4`, `fr.mp4`, …), shown in the app's "Watch the tour". Made by Tanucam from the app's own screens, with public-domain Bible text and synthetic narration.

## App tour videos

`tour/current.json` tells the app which tour videos to play: the commit (`rev`) and folder (`path`).
To publish a new tour, commit the videos in a new folder (for example `tour/v2/<lang>.mp4`), then point
`current.json` at that commit and folder. The app picks it up the next time someone opens the tour, with no app update.

Current: `tour/v5`, a narrated tour of every feature (reading plan, church readings, church library, explanations, read-aloud, games, prayers, lock-screen psalm, sharing, settings) ending with a "Why download it?" summary, in all 13 languages.
