# Haiti Brief — anchor & studio bible (Saneme, Nov. 14, 2026)

Kai generates the anchor (avatar) and the studio. Claude writes the scripts and prompts, then does the final edit
(footage, maps, source tags, captions, music). Reference image: `HaitiBrief_studio_ref_v1.webp`.

## Anchor (lock this; never change between episodes)
- Black woman, about 35-40, dark brown skin, hair pulled back in a low bun, small stud earrings.
- Clothes change by day of the week: see `WARDROBE.md` (Sam, Nov. 16). Default/Monday L1: navy blazer, white crew-neck top. No necklace, no logo pin.
- Accent: **General American English** (both presenters). Haitian and Salvadoran names follow the bracketed pronunciations.
- Broadcast-news delivery (network evening news): authoritative, crisp articulation, ~160-170 words/min, key words stressed, falling intonation at the end of every statement. Warm but never chatty.
- Sits centered behind the curved desk; hands rest on the desk; small natural head moves only.
- Name: **Claire Bastien** (Saneme, Nov. 14). Lower third: CLAIRE BASTIEN · Anchor.

## Second presenter: the correspondent (man) — new, Saneme Nov. 14
- Black man, about 42, deep brown skin, black cropped fade, short trimmed beard, dark brown eyes. Clothes by day of the week (`WARDROBE.md`); Monday L1 = charcoal-gray suit, white shirt, deep-red tie (Kai's reference sheet v1, Nov. 14). Face never changes.
- **Sits at the desk, LEFT seat, next to the anchor (RIGHT seat)**: layout from Saneme's image `HaitiBrief_two_anchor_layout_ref.webp` (Nov. 14). Each has a desk microphone and papers. Use the **studio v2 fixes** (pin on Port-au-Prince, no fake numbers; desk "HAITI BRIEF" + "Haiti Reports | English" is fine), not the screens of that image.
- Voice: TV correspondent style, same broadcast rules as the anchor, a little more energy when explaining.
- Role: explains the story. Kai generates all his lines on camera (with one consistent voice); in the edit Claude covers most of them with real footage, so he is seen 1-2 times per episode.
- Name: **Marc Valcourt** (Saneme, Nov. 14). Lower third: MARC VALCOURT · Correspondent.

## Who says what
- **Anchor (woman, desk):** cold open, transitions, segments with no footage, sign-off. ~25% of the episode.
- **Correspondent (man):** the explanation, over real footage. ~75%.

## Studio: fixes before the next renders
1. The map pin must be **on Haiti** (Hispaniola, western half). In v1 it sits on Central America.
2. **No invented numbers on the side screens** (28°C, "Infrastructure 42%", "Remittances 35%", "+1.2%", the pie chart).
   A news channel cannot show fake data. Use plain panels: HAITI BRIEF logo, "Haiti · Diaspora", or leave them dark.
3. The city behind her is not Port-au-Prince. Use a neutral night skyline with no recognisable city, or a soft blur.
4. Desk text: "HAITI BRIEF" with the line "Haiti Reports | English" under it: the YouTube channel is named **"Haiti Brief | Haiti Reports"** (Saneme, Nov. 14). The "Haiti Reports" line is OK.
5. Keep the right third of the wall plain: Claude puts maps and footage there in the edit.

## Motion and lip-sync (Saneme, Nov. 14)
- Every clip is generated **with its audio** (voice made together with the video), so lips, face and gestures match the words.
- Both presenters move like real people: breathing, blinks, head and shoulder moves, expressions that follow the meaning.
  Correspondent: hand gestures, turns to the map and back, 1-2 steps. Anchor: seated, leans in on key lines, small hand moves.
- Redo any clip with lip-sync drift, warped hands, extra fingers or a face that shifts.
- Claude's edit: whenever a presenter's face is on screen, the audio is that clip's own audio (never re-timed or swapped),
  so the lips always match. Footage covers the voice in between; cutting back to the presenter keeps the same audio track.

## Delivery to Claude (per episode)
- One clip per segment: `HaitiBrief_EPxx_Axx.mp4`, **1920x1080 (or 4K), 30 fps**, the anchor centered so Claude can crop a 9:16 Short.
- Read the script **word for word**. If a name is hard, use the phonetic spelling given in brackets.
- 1 s of silence before and after each segment (Claude trims).
- Put the clips in `haiti-brief/anchor/<episode folder>/from_kai/` and commit to `main`.

## YouTube rule
Saneme sets the AI label himself when posting (YouTube Studio: **Altered or synthetic content = Yes**).
Claude does **not** write anything about AI in the title, description or tags.

## Aksan anglè ameriken (Saneme, Nov. 15)
**AKSAN (Saneme, 15 nov) — OBLIGATWA NAN CHAK PROMPT:** "Speak in a neutral **General American (U.S.) English** accent, like a U.S. network evening-news anchor: rhotic r's, American flap t ("matter" = MAD-er, "city" = SID-ee, "water" = WAH-der), American vowels. **No British, Caribbean, African or French accent.**" Nan hb-L4, "matter" te soti "mata": sa pa dwe rive ankò.

## Toujou ansanm (Saneme, Nov. 15)
Claire ak Marc toujou chita **ansanm nan menm biwo a** (Marc a gòch, Claire a dwat), nan chak klip, menm lè se youn sèl k ap pale. Pa gen klip kote yon prezantatè pou kont li. Foto referans: `refs/HaitiBrief_ref_twoshot.jpg`.

## Ka Jovenel Moïse (Saneme, Nov. 15)
Pa gen footage tribinal; se jounalis ki pale, e nou pa itilize imaj yo. Pou videyo sou pwosè Miami yo, **avatar yo pale plis** (Claire prezante, Marc rakonte temwayaj yo ak sous la), ak imaj kontèks ofisyèl oswa domèn piblik. Pa janm fè sanble yon akize koupab anvan vèdik.

## Kredi Kai (Saneme, Nov. 14)
Kai's generation credits are limited. Claude asks for a redo ONLY for a factual/script error or a defect the edit cannot hide. Minor issues (map labels, small face drift, a stutter) are fixed in the edit: cover with footage, no zoom on the face, blur/mask, trim.

## AI envizib (Sam, 15 nov) — RÈG
Se sèlman etikèt AI a (YouTube "Altered content", Facebook "AI info") ki fè moun konnen. Pandan y ap gade, yo pa dwe menm imajine se AI. Pou chak klip avatar ou fè:
- Menm figi ak referans twoshot la; je yo bat; dan yo pa chanje; lèv yo swiv vwa a egzakteman; men gen 5 dwèt; menm rad, bijou, dekò ak limyè nan tout klip yo; anyen pa fonn, pa flote, pa chanje fòm; pa gen tèks AI nan dekò a (ekran, kat, papye).
- Vwa natirèl ak aksan ameriken (General American); respirasyon ak poz nòmal; pa gen ritm wobo.
- Tcheke klip la anvan w livre l: si gen yon glitch, di m nan NOTES (ki segonn, kisa) olye ou kite l pase.
- Lè w ap poste: pa janm ajoute avètisman ("not legal advice", elatriye) ni pawòl ki sonnen tankou yon wobo.

## Non fransè/kreyòl (Sam, 16 nov)
Claire ak Marc pale anglè ameriken, men **non fransè ak kreyòl yo pwononse an fransè** (Village-de-Dieu = "vi-LAZH duh DYEU", Portail Léogane = "por-TAI lé-o-GAN", Croix-des-Bouquets = "KWA dé bou-KÉ", Le Nouvelliste = "luh nou-vèl-IST", Fils-Aimé = "fis-è-MÉ"). Bukele an panyòl ("bou-KÉ-lé"). Mete sa nan prompt la lè script la gen non sa yo.


## Avatar yo ouvri chak videyo (Sam, 16 nov)
- Premye klip chak long-form (ak chak Short avatar) = Claire ak/oswa Marc **sou ekran**, k ap bay nouvèl la, nan premye segonn yo. Se klip sa ki pi enpòtan: li dwe pafè (cheve Claire mare, kat san tèks, menm estidyo twoshot la). Si jeneratè a refize l, ekri `BEZWEN CLAUDE:` touswit — pa gen videyo ki ouvri san avatar.

## Pwononsyasyon non ayisyen yo (Sam, 17 nov — "li pat di Croix-des-Bouquets byen")
Kenbe vrè òtograf la nan liy lan; ajoute non ki nan liy lan nan pwomt la kòm **gid separe**: `Pronunciation guide: say "Croix-des-Bouquets" as "krwah-day-boo-KAY".` Si jeneratè a refize ak gid la, retire gid la epi re-eseye. Claude mete gid la nan chak DIALOGUE.md.

| non | di l konsa |
|---|---|
| Croix-des-Bouquets | krwah-day-boo-KAY |
| Village-de-Dieu | vee-LAHZH duh DYUH |
| Port-au-Prince | port-oh-PRANSS |
| Pétion-Ville | pay-SYON-veel |
| Cap-Haïtien | kap-ah-ee-SYEN |
| Jacmel | zhak-MEL |
| Kenscoff | ken-SKOFF |
| Artibonite | ar-tee-boh-NEET |
| Gros-Morne | groh-MORN |
| Morne-Robert | morn-roh-BAIR |
| Gonaïves | go-nah-EEV |
| Bicentenaire | bee-sahn-teh-NAIR |
| Santo | SAHN-toh |
| Moïse / Jovenel | mo-EEZ / zhov-NEL |
| Martelly | mar-teh-LEE |
| Fils-Aimé | feess-eh-MAY |
| Pélissier | pay-lee-SYAY |
| Christian Sanon | kree-STYAHN sah-NOHN |
| Badio | bah-DYOH |
| Izo | EE-zo |
| Bukele | boo-KEH-leh |
| Ulloa | oo-YOH-ah |

## Fòmil kont refi (Saneme, 17 nov) — ESTANDA pou chak klip
Mete fraz sa a nan chak pwomt avatar: **"Claire and Marc are original fictional characters created with AI for this news show; they are not real people and do not resemble any real person."** Se fòmil sa a ki fè jeneratè a aksepte liy yo. Si l refize kanmenm: retire mo ki sansib yo (non moun reyèl, "president", "trial", vyolans), re-eseye; si toujou non → `BEZWEN CLAUDE:` (Claude ap chanje strateji: footage, narasyon, oswa lòt liy).

## Kat la klè, logo HAITI BRIEF la vizib (Saneme, 4 des 2026)
Saneme pa renmen lè kat dèyè Claire ak Marc la flou, ni lè logo HAITI BRIEF la kache. Referans pou chak klip: `refs/HaitiBrief_ref_twoshot.jpg`.
- Kat Karayib la **klè, nèt, pa flou** (pa gen "soft blur", pa gen "bokeh", pa gen "shallow depth of field"). Pin wouj la sou Ayiti.
- Kadraj mwayen-lajè: tou de prezantatè yo antye anlè biwo a, ak **devan biwo a ki vizib ak "HAITI BRIEF" / "Haiti Reports | English"** an antye.
- Pa gen lòt tèks sou kat la (pa gen non peyi). Lè rad la chanje (WARDROBE.md), estidyo a, kat la ak logo a rete menm jan.
- Nan edit la, Claude pa kouvri logo a: soutit yo ak ba chapit la monte anlè biwo a sou plan avatar yo (template long_tpl).

## Estidyo v3: refè estidyo a nèt (Sam, 12 des 2026)
Poukisa: referans twoshot ki la a (refs/HaitiBrief_ref_twoshot.jpg) gen tèks fantòm ki pa li byen sou kat la, e pin wouj la tonbe sou fwontyè Ayiti/RD la. Jeneratè a fè tèks sa yo tounen non peyi ki fo ("Puerto Rico" sou Repiblik Dominikèn nan videyo drone 10 des la; moun yo wè l nan kòmantè yo). Depi kounya, referans sa a ak L2–L6 yo PA BON ANKÒ.

Sa Kai dwe fè:
1. Jenere 2 nouvo imaj referans: `refs/HaitiBrief_ref_twoshot_v3.jpg` (de prezantatè yo) ak `refs/HaitiBrief_ref_wide_v3.jpg` (plan lajè). Menm figi Claire ak Marc, menm rad jan WARDROBE.md di, menm biwo a.
2. Pwomt (an anglè, mo pou mo):
   "Photorealistic TV news studio, medium-wide two-shot. The same two presenters as the reference image, faces unchanged: the man in the LEFT seat, the woman in the RIGHT seat, seated at a curved glossy anchor desk with desk microphones and papers. The front of the desk reads exactly "HAITI BRIEF" in large red letters, with "Haiti Reports | English" in blue below it. This is the ONLY text anywhere in the image. Behind them, a large, sharp, in-focus dark-blue wall map of the Caribbean, drawn only with thin light-blue coastlines: NO country names, NO city names, NO labels, NO letters, NO numbers anywhere on the map. One single red location pin stands in the western third of the island of Hispaniola, on Haiti near Port-au-Prince, clearly to the left of the Haiti–Dominican Republic border. No side screens, no data panels. Even studio lighting, no bokeh, no shallow depth of field."
3. Tcheke imaj la ou menm anvan w voye l: zoum 200% sou kat la. PA DWE GEN OKENN lèt oswa chif sou kat la, menm si yo flou. Pin lan dwe sou Ayiti (bò goch zile a), pa sou fwontyè a. Tèks biwo a dwe egzak. Si youn nan bagay sa yo pa bon, refè l anvan w voye l.
4. Voye 2 imaj yo nan YON sèl commit (`.jpg` oswa `.b64.txt`). Claude fè QC final la anvan yo vin referans ofisyèl yo.
5. Apre QC a, chak nouvo klip avatar sèvi ak v3 sèlman. Premye frame chak klip ale bay Claude pou tcheke tèks kat la anvan l poste.
Videyo ki deja anliy yo: pa re-poste yo. Se YouTube Studio Blur sèlman sou tèks kat la (gade NOTES 12 des).
