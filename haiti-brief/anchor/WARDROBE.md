# Haiti Brief — wardrobe calendar for Claire & Marc (Sam, Nov. 16, 2026)

**Rule:** the avatars do NOT wear the same clothes in every video. The **face, hair (Claire: low bun), skin, voice and studio never change**; only the clothes change, by **day of the week**. Inside one video **every clip uses the same look** (no outfit change mid-video). Jewelry: Claire small stud earrings only; no logos, no text on clothes.

| Look | Day | Claire (RIGHT seat) | Marc (LEFT seat) |
|---|---|---|---|
| **L1** | Monday | Navy blazer, white crew-neck top | Charcoal-gray suit, white shirt, deep-red tie |
| **L2** | Tuesday | Burgundy blazer, black crew-neck top | Navy suit, light-blue shirt, navy tie |
| **L3** | Wednesday | Ivory/cream blazer, black top | Dark-gray suit, white shirt, silver-gray tie |
| **L4** | Thursday | Emerald-green silk blouse, black blazer | Black suit, light-gray shirt, burgundy tie |
| **L5** | Friday | Royal-blue structured dress, three-quarter sleeves | Light-gray suit, white shirt, navy tie |
| **L6** | Saturday + Sunday | Black blazer, deep-red top | Navy blazer, white open-collar shirt (no tie) |

- **Which look?** The look of the day the video is **published** (ET). A video made the night before for a 9 AM post uses the next day's look.
- **Series "Who Killed President Jovenel Moïse?":** same rule (day of publication). Exception: S1E1 clips already delivered in L1 keep L1.
- **Reference images (Kai):** one two-shot per look, same faces/studio as `refs/HaitiBrief_ref_twoshot.jpg`: `refs/HaitiBrief_ref_twoshot_L1.jpg` … `_L6.jpg`. Every avatar prompt starts from the reference of its look and says the outfit in words too. Until a look's reference exists, use L1.
- **QC (Claude):** outfit matches the look of the day, same outfit in every clip of the video, nothing else changed (face, hair, studio, map without text).

## Referans Pinterest pou rad yo (Sam, 12 des 2026)
Jiska kounya rad yo te dekri ak mo sèlman, kidonk jeneratè a envante detay yo (twal, koupe, pli), e sa sanble AI. Depi estidyo v3 a:
- Kai chèche sou Pinterest (ak koneksyon Sam nan navigatè l) **1 a 2 foto reyèl** pou chak look L1–L6, pou Claire ak pou Marc: prezantatè nouvèl oswa moun ki abiye pwofesyonèl, foto moun tout bon (PA imaj AI), san logo, san tèks sou rad la.
- Rad sèlman: pa janm pran figi, cheve oswa kò moun ki sou foto a. Figi Claire ak Marc soti nan referans pa nou sèlman.
- Mete foto yo nan `refs/wardrobe/HaitiBrief_wardrobe_L1_claire.jpg`, `..._L1_marc.jpg`, elatriye, nan menm commit ak referans estidyo v3 yo.
- Nan chak pwomt avatar: referans figi (twoshot v3) + foto rad look jou a + rad la ekri ak mo tou.
- Si w jwenn yon pi bon foto pou yon estidyo nouvèl reyèl (limyè, biwo, kat san tèks), mete l tou kòm referans dekò.
- Claude tcheke rad la nan QC a (menm rad nan tout klip yo, pa gen logo, li sanble reyèl).
