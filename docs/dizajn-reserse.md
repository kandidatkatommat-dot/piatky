# Piatky – dizajnová rešerš (konkurencia a inšpirácie)

Dátum: 2026-11-27 · Účel: podklad pre redizajn „WOW, award-level“ pri zachovaní funkcií.
Rozsah: 16 aplikácií, z toho 13 podrobne. Zdroje sú pri každej technike. Čo nemá zdroj, je označené.

Legenda obrazoviek: **Dnes** · **Mesiac** · **Rok** · **Editor** (sheet úpravy piatku) · **Zástupca** (read-only odkaz zástupkyne/zástupcu).

---

## 1. Aplikácie a techniky, ktoré sa oplatí ukradnúť

### 1.1 (Not Boring) Habits – Andy Works (ADA 2022 Delight & Fun)
- **Long-press namiesto ťuknutia** pre potvrdenie: akcia je zámerná, nedá sa spustiť omylom; animácia „nabíjania“ začne hneď pri dotyku, pri predčasnom pustení sa prehrá spätne. → zdroj: https://notbor.ing/words/the-most-satisfying-checkbox
- **Celá plocha je cieľ** (tap & hold kdekoľvek) – lepšia objaviteľnosť, menej chýb. → tamže
- **Vrstvená spätná väzba**: animácia + zvuk („swell → ka-thunk“) + haptika odvodená zo zvuku (frekvencia a amplitúda). → tamže
- **Prechody rotáciou a škálou, nie fade**; farby výbuchu sa prefarbia podľa zvoleného „skinu“. Monochrómny základ so zábleskami farby. → tamže; https://www.tapsmart.com/apps/review-not-boring-habits/

### 1.2 Streaks – Crunchy Bagel (ADA 2016)
- **Veľké tlačidlo na úlohu, „tap and hold to mark it done“** – odvážna jednoduchosť. → https://apps.apple.com/us/app/streaks/id963034692
- **Obmedzený počet položiek na deň (6)** – zámerné obmedzenie; autor pozoroval, že po 4–5 splnených chce človek dokončiť aj zvyšok. → https://apps.apple.com/us/iphone/story/id1544530651
- Paralela pre Piatky: 7 vyučovacích hodín je presne „uzavretá sada“, ktorú chce človek dokončiť.

### 1.3 Gentler Streak (ADA 2024 Social Impact)
- **Stav „chorý / zranený / prestávka“ nerozbíja sériu** – život sa deje, aplikácia to nepenalizuje. → https://www.sketch.com/blog/gentler-streak
- **Štatistiky preložené do vety v ľudskej reči** („Statistics are just numbers. Without knowing how to interpret them, they are meaningless.“). → https://developer.apple.com/news/?id=3m0ht22s
- **Mesačný súhrn porovnáva so sebou, nie s inými**; tón „supportive but not cheesy, motivating but not fake-hyped“. → tamže; sketch.com (vyššie)
- **Teplá, „cozy“ paleta** + jedna maskotová ilustrácia (Yorhart) iba na kľúčových miestach. → sketch.com (vyššie)

### 1.4 Duolingo – séria (streak)
- **Veľké oslavy iba na míľnikoch** (týždeň, mesiac, 100 dní, rok); bežný deň dostane malú animáciu. → https://blog.duolingo.com/how-duolingo-streak-builds-habit ; https://blog.duolingo.com/streak-milestone-design-animation
- **Míľnik ako „power-up“ – postava sa premení**, nie len sa zobrazí číslo; animácia ladená cez viac hrubých prechodov na rytmus a energiu. → blog.duolingo.com/streak-milestone-design-animation
- **Štvorcová zdieľacia karta** míľnika priamo z aplikácie. → tamže
- **Streak Freeze** – ochrana pred stratou série, prázdne obrysy plameňa = nevyužitá ochrana. → blog.duolingo.com/how-duolingo-streak-builds-habit

### 1.5 Apple Activity rings (Fitness)
- **Vizuál namiesto čísla** – Jay Blahnik: trackery ukazovali čísla, krúžky sú postavené na obraze. → https://www.macworld.com/article/3183369/ring-toss-why-the-apple-watch-activity-goals-need-an-update.html ; https://www.engadget.com/2015/03/10/apple-watch-activity-design/
- **Fixné, nemenné farby s jednoznačným významom** (Move/Exercise/Stand, HIG zakazuje meniť farbu či opacitu). → https://developer.apple.com/design/human-interface-guidelines/activity-rings
- **Mesačná výzva + „Perfect Month“ odznak** za každý mesiac. → https://www.wareable.com/apple/how-to-view-earn-apple-watch-awards-challenges-badges-achievements
- > ⚠️ NEOVĚŘENO: detaily HIG (tmavá stopa nevyplnenej časti, okrúhle konce) – stránka HIG sa nenačítala, uvádzam z bežnej praxe.

### 1.6 Things 3 – Cultured Code (2× ADA)
- **Detail ako karta, zvyšok zoznamu ustúpi do pozadia** („card-like form while the rest of the list fades“). → https://www.macstories.net/reviews/things-3-beauty-and-delight-in-a-task-manager/
- **Dominuje biely priestor**, farba „sparingly“, tučné nadpisy. → tamže
- **Magic Plus**: tlačidlo, ktoré sa dá ťahať tam, kam má nová položka patriť. → https://9to5mac.com/2017/05/19/friday-5-things-3-video-top-features/
- **„This Evening“** – jeden zoznam dňa rozdelený na časti bez novej obrazovky. → macstories (vyššie)

### 1.7 Structured – denný plánovač
- **Jeden deň = jedna časová os**, úlohy a udalosti v jednom pruhu; zobrazuje „čo ďalej“ a koľko času je naplánované. → https://apps.apple.com/us/story/id1617602317
- **Zámer „zobraziť len to, na čom práve pracuješ“** (single-task view) – autor: „I don't worry about anything but one task at that time.“ → tamže
- **Replan** – zmeškané úlohy sa preplánujú automaticky. → https://apps.apple.com/us/app/structured-daily-planner/id1499198946

### 1.8 Hours – Tapity (autori sú držitelia ADA)
- **Časová os hore (~7 h dňa), pod ňou časovače**; bežiaci blok rastie doprava, ikona pulzuje. → https://www.macstories.net/reviews/hours-simple-and-beautiful-time-tracking/
- **Oprava chýb priamo na osi** – medzery a zabudnuté časovače sú vidno, oprava pár ťuknutiami; pri nočnom behu sa aplikácia sama opýta. → tamže; https://apps.apple.com/app/hours-time-tracking/id895933956
- **Fyzikálne animácie zámerne pomalšie**, aby boli postrehnuteľné periférne. → macstories (vyššie)

### 1.9 Timery (klient Toggl Track)
- **Widgety a Live Activity s bežiacim počítadlom** – „remove the need to ever open the app“. → https://www.imore.com/time-tracking-app-timerys-new-widgets-remove-need-ever-open-app ; https://www.macstories.net/reviews/timerys-updated-widgets-enable-starting-and-stopping-timers-pagination-and-more/
- **Uložené časovače** = jedno ťuknutie na štart opakovanej činnosti. → tamže

### 1.10 Toggl Track
- **Kalendárový pohľad: záznamy zafarbené farbou projektu**, čítateľné na prvý pohľad. → https://toggl.com/blog/calendar-view-feature
- **Plán vs. skutočnosť na jednej obrazovke** (Toggl 2.0). → https://docs.toggl.com/toggl-2-0-mobile-app

### 1.11 Copilot Money (ADA 2024 finalista)
- **Teplá skoro-čierna namiesto #000** (`#000814`), vrstvené povrchy (`#001533`, `#00204D`), mäkká biela text `rgba(255,255,255,.9)`. → https://blakecrosley.com/guides/design/copilot-money
- **Jasné farby len na dátach a interakcii, nikdy na „chrome“**. → tamže
- **Monumentálne číslo**: 112 px, semibold, letter-spacing −2 %, line-height 0.9. → tamže
- **Grafy sú navigácia** (ťuk na segment, swipe mení obdobie), progresívne odhaľovanie. → tamže; https://developer.apple.com/articles/copilot-money
- > ⚠️ NEOVĚŘENO: hex hodnoty pochádzajú z analýzy tretej strany (blakecrosley.com), nie od tímu Copilot.

### 1.12 Amie – kalendár
- **Farba udalosti = primárna navigácia**; CTA modrá je zámerne iná než kalendárová modrá. → https://blakecrosley.com/guides/design/amie
- **Teplé neutrály**: pozadie `#FAFAFA`, text `rgb(23,23,23)`, sekundárny `rgb(92,92,92)`; hĺbka hlavne rozdielom pozadí, tiene 4 % / 12 %. → tamže
- **Choreografia vstupu**: 0,3 s, stagger 0,05 s, scale 0,75→1 + fade. Inter, mriežka 4 px. → tamže
- > ⚠️ NEOVĚŘENO: rovnako analýza tretej strany.

### 1.13 Whoop
- **Domov = tri číselníky (Sleep/Recovery/Strain), každý vedie na vlastný detail**. → https://www.whoop.com/us/en/thelocker/the-all-new-whoop-home-screen/ (403, obsah z výsledku hľadania); https://the5krunner.com/2023/03/28/new-whoop-home-screen-looks-pretty-but-is-it-as-intuitive/
- **Brand manuál: každé skóre má svoju fixnú farbu (Strain `#0093E7`, Sleep `#7BA1BB`), tmavý gradient `#283339 → #101518`; iné farby pre skóre = „don't“.** → https://developer.whoop.com/assets/files/WHOOP%20-%20Brand%20&%20Design%20Guidelines-bdea3554e94b4ea09e68695b1e8dc8e7.pdf

### 1.14 Oura
- **Redukcia z 5 kariet na 3**; skóre ako skratky na vrchu „Today“. → https://ouraring.com/blog/cs/new-oura-app-experience/
- **Redizajn agentúry Instrument: „clarity and simplified navigation“** – bohaté dáta, ktoré staré UI nevedelo „predať“. → https://instrument.com/work/oura-app
- Poučenie z recenzií: časť používateľov hodnotila redizajn horšie → meniť vizuál, nie mentálny model. → https://apps.apple.com/app/1043837948

### 1.15 Monzo – Year in Monzo
- **Ročná rekapitulácia ako osobný príbeh**, text a dizajn vznikajú spolu, cieľ = niečo, čo chce človek zdieľať. → https://monzo.com/blog/how-we-wrote-5-million-years-in-monzo ; https://community.monzo.com/t/year-in-monzo-2024-is-here/172368

### 1.16 Krátko
- **Fantastical** – prirodzený jazyk ako vstup („Lunch with John on Friday at 1pm“). → https://apps.apple.com/us/app/fantastical/id718043190
- **Finch** – deň končí „gratitude moment“, maskot sa vracia s príbehom. → https://apps.apple.com/app/id1528595748
- **Bevel** – finalista App Store Awards 2026 (Apple Watch) za „turning fitness data into actionable insights“, nie ADA. → https://www.gearpatrol.com/?p=1059081
- Revolut, Clockify, Jibble, Harvest, Timing, Notion Calendar, Athlytic, Apple Health: > ⚠️ NEOVĚŘENO – nenašiel som dizajnový zdroj s konkrétnymi technikami, nepoužité.

---

## 2. Prierezové princípy → konkrétna zmena v Piatkoch

| # | Princíp (zdroj) | Zmena v Piatkoch |
|---|---|---|
| P1 | **Jeden glyf naprieč mierkami** (Activity rings, Whoop dials) | 7-dielny „piatkový kruh“ je ten istý symbol na **Dnes** (veľký, 260 px), **Mesiac** (40 px pri každom piatku namiesto segmentového pruhu), **Rok** (14–18 px v heatmape namiesto štvorčekov), **Zástupca** (rovnaký, aby čítala to isté). |
| P2 | **Fixné sémantické farby, nikdy dekorácia** (Apple HIG, Whoop, Copilot) | 6 stavov = 6 farieb, rovnaké všade (paleta v kap. 3). Akcentová farba UI ≠ farba „odučené“ (Amie: CTA ≠ kategória). Chrome (tab bar, hlavičky) ostáva neutrálny. |
| P3 | **Zámerné potvrdenie long-pressom** (Not Boring, Streaks) | **Dnes**: hlavná akcia „Odučené“ = podrž 600 ms; kruh sa počas držania plní, pustenie = spätný chod. Príchod/Odchod ostáva ťuk (je to časová pečiatka, rýchlosť > ceremónia). |
| P4 | **Oslava len na míľniku, bežný deň potichu** (Duolingo) | Bežný piatok: 7 segmentov naskočí + krátka haptika. Veľká oslava len: posledný piatok mesiaca („Mesiac uzavretý“), koniec polroka, koniec školského roka. |
| P5 | **Neprítomnosť nie je zlyhanie** (Gentler Streak, Duolingo Freeze) | Dovolenka/PN/sviatok/zrušené školou majú vlastný pokojný vzor (šrafa / obrys), **nikdy červený „chýba“**. Séria „piatkov bez dlhu v zázname“ sa prerušuje len nevyplneným piatkom, nie absenciou. |
| P6 | **Veta nad grafom** (Gentler Streak, Apple Charts HIG ⚠️) | **Mesiac** začína vetou: „V novembri si odučil 3 zo 4 piatkov – 21 hodín + 2 navyše.“ Až potom čísla. Na **Zástupcovi** je to presne text pre mzdovú učtáreň. |
| P7 | **Monumentálne číslo, tabulárne cifry** (Copilot) | Hlavné číslo mesiaca (hodiny) 88–112 px, tracking −2 %, line-height 0.9, `font-variant-numeric: tabular-nums`; zvyšok výrazne menší (mierka 1 : 3). |
| P8 | **Deň ako časová os, „teraz“ zvýraznené** (Structured, Hours) | **Dnes**: rozvrh 07:50–14:10 ako vertikálna os so 7 blokmi + prestávky; „teraz“ linka s bodkou, aktuálna hodina expanduje (zostávajúce minúty). Mimo piatku sa os skolabuje na jeden riadok „Najbližší piatok o 3 dni“. |
| P9 | **Oprava priamo na osi** (Hours) | **Editor**: 7 blokov ako prepínače (ťuk = odučené/neodučené), ťah prstom cez bloky = hromadné označenie; extra hodiny ako „+“ blok za 7. hodinou. |
| P10 | **Detail ako karta nad stlmeným kontextom** (Things 3) | **Editor** = bottom sheet, pozadie sa zmenší na 0,96 a stmavne; sheet má jeden veľký stavový výber (6 dlaždíc) hore, detaily pod ním. |
| P11 | **Menej kariet, skóre hore** (Oura 5→3) | Ostať pri 3 kartách; nepridávať štvrtú. „Doplniť“ backlog nie ako zoznam na konci, ale ako **badge na kruhu** („2 piatky čakajú“) → ťuk otvorí sériu editorov za sebou. |
| P12 | **Choreografia vstupu** (Amie) | Zoznamy: 0,3 s, stagger 40–50 ms, scale 0,96→1 + fade; heatmapa **Rok** sa „vyplní“ stĺpec po stĺpci (september → jún) pri prvom otvorení za reláciu. |
| P13 | **Zdieľateľný artefakt** (Duolingo share card, Monzo) | **Zástupca/Mesiac**: „výkaz“ ako karta vo formáte A6/štvorec (PNG + PDF) s kruhmi piatkov a vetou – dá sa poslať do mailu namiesto CSV. |
| P14 | **Glance bez otvárania** (Timery) | PWA: dynamický titulok záložky/odznak ikony (počet čakajúcich piatkov); ⚠️ NEOVĚŘENO podpora Badging API na iOS PWA. |
| P15 | **Ročný príbeh** (Monzo) | **Rok**: na konci júna „Školský rok v číslach“ – 3–5 obrazoviek (piatky, hodiny, najdlhšia séria, prvý/posledný príchod). |

---

## 3. Vizuálny smer

### 3.A PRIMÁRNY: „Papier a atrament“ (teplý minimalizmus, dáta farebné, rám tichý)

**Myšlienka:** školský zošit – teplý papier, tmavý atrament, farba len tam, kde je dátum s významom. Kombinuje Copilot (farba len na dátach), Amie (teplé neutrály), Gentler Streak (pokojný tón).

**Paleta – neutrály**

| Token | Light | Dark |
|---|---|---|
| `--bg` | `#F6F4EF` | `#0E0E0C` |
| `--surface` | `#FFFFFF` | `#181816` |
| `--surface-2` (vnorené, segmentované) | `#EFECE5` | `#22221F` |
| `--line` | `#E3DFD6` | `#2E2D29` |
| `--text` | `#1B1A17` | `#F3F1EA` (≈ 92 % biela) |
| `--text-2` | `#6B675E` | `#A19D92` |
| `--text-3` | `#A39E92` | `#6C685F` |
| `--accent` (UI, CTA) | `#1B1A17` (atrament) | `#F3F1EA` |

**Paleta – sémantické stavy (fixné, všade rovnaké)**

| Stav | Light | Dark | Vzor (prístupnosť) |
|---|---|---|---|
| Odučené | `#1E9E5A` | `#3DDC84` | plná výplň |
| Extra hodiny | `#0A8F8F` | `#2ED3C6` | plná + „+“ |
| Dovolenka | `#E59A1F` | `#FFB547` | šrafa 45° |
| PN | `#D9534F` | `#FF6B66` | bodky |
| Zrušené školou | `#7A7F8A` | `#8E94A0` | obrys |
| Sviatok | `#6E56CF` | `#9B87F5` | obrys + bodka |
| Nevyplnené (dlh) | `--line` | `--line` | prerušovaný obrys |

> ⚠️ NEOVĚŘENO: kontrast hodnôt (WCAG ≥ 3:1 pre grafické prvky proti `--surface`) – pred implementáciou overiť nástrojom.

**Typografia (Google Fonts)**
- Display / čísla: **Bricolage Grotesque** 600–800 (variabilné `opsz`), hodiny a „X/Y“.
- Text a UI: **Inter** 400/500/600, `tabular-nums` pre časy.
- Mierka (px): 12 · 13 · 15 · 17 · 20 · 28 · 44 · 88 (mobil) / 112 (≥ 420 px šírka). Display: tracking −2 %, line-height 0,9.
- > ⚠️ NEOVĚŘENO: úplné pokrytie slovenskej diakritiky (ľ ĺ ŕ ť ď ô) v Bricolage Grotesque – overiť v Google Fonts „latin-ext“ a renderom vety „Ľubovoľný ťažký piatok, ôsma hodina“.

**Tvar a priestor**
- Mriežka 4 px; medzery 4 · 8 · 12 · 16 · 24 · 32 · 48; okraj obrazovky 20 px (min. 16 px).
- Polomery: 8 (čipy) · 14 (riadky, dlaždice) · 22 (karty) · 32 (sheet hore) · 999 (pill, tab bar).
- Hĺbka primárne rozdielom `--bg`/`--surface`, tieň max. `0 1px 2px rgb(0 0 0/.04), 0 8px 24px rgb(0 0 0/.06)` (Amie 4 % / 12 % princíp).

**Pohyb**
- Pružina štandard: `cubic-bezier(.2,.8,.2,1)` 280 ms; sheet 380 ms; nič nad 500 ms okrem oslavy.
- Vstup zoznamov: stagger 40 ms, scale .96→1 + opacity (Amie).
- Long-press 600 ms s okamžitou spätnou väzbou, reverz pri pustení (Not Boring).
- `prefers-reduced-motion`: oslava = statický stav + text, bez konfiet; stagger vypnutý.
- Haptika: `navigator.vibrate` (Android) – 7 krátkych impulzov 8 ms po 60 ms pri plnení segmentov, 1 dlhší 20 ms na záver. > ⚠️ NEOVĚŘENO: iOS Safari `navigator.vibrate` nepodporuje; prípadné obchádzky (napr. `<input type="checkbox" switch>` v iOS 18) neoverené – na iOS počítať len s vizuálom.

**Signature element – „Piatkový kruh“ (7 oblúkov)**
- Kruh rozdelený na **7 oblúkov = 7 vyučovacích hodín** (medzery 3° = prestávky), stredom ide čas.
- **Dnes**: počas vyučovania sa aktuálny oblúk plní v reálnom čase ako ručička; odučené oblúky sú plné zelené, budúce ako tenká stopa. Extra hodiny = **ôsmy, vonkajší tenký oblúk**.
- **Mesiac**: každý piatok v zozname má svoj malý kruh (namiesto segmentového pruhu) – zástupca na prvý pohľad vidí 7/7 vs. 4/7.
- **Rok**: heatmapa = mriežka mini-kruhov (mesiac × piatok); dovolenka/PN ako šrafované plné kolieska.
- Prečo WOW: jeden vlastný, okamžite rozpoznateľný glyf (ako Activity rings), ktorý je zároveň presný dátový záznam. Žiadna konkurencia nemá „rozvrh ako ciferník“.

**Oslava**
- *Bežný piatok:* po long-pressi „Odučené“ sa 7 oblúkov rozsvieti postupne v smere hodín (7 × 60 ms) + haptika; v strede sa číslo „7“ preklopí na „✓“ (rotácia + scale, nie fade). Spolu ≤ 900 ms.
- *Míľnik (posledný piatok mesiaca):* kruh sa „zavrie“ a odletí do miniatúry mesiaca; na obrazovke sa zjaví karta „November uzavretý · 4/4 piatky · 28 h“ s tlačidlom **Poslať zástupkyni** (share karta, P13). Jemné konfety len vo farbách stavov, ktoré v mesiaci nastali.
- *Koniec roka:* „Školský rok v číslach“ (P15).
- Tón textov: vecný, ľudský, bez hype („Dobrá práca, piatok je uzavretý.“, nie „Úžasné!!! 🔥“) – Gentler Streak.

### 3.B ALTERNATÍVA: „Tabuľa“ (dark-first, kriedový charakter)

- Myšlienka: tmavozelená školská tabuľa, kriedová typografia čísel, žltá krieda ako akcent. Silnejšia identita, viac „hravá“ (smer Not Boring), riziko: menej formálne pre zástupcu.
- Neutrály: Dark `--bg #0F1C17`, `--surface #16251F`, `--surface-2 #1E3029`, `--text #EFEDE4`, `--text-2 #A7B3AC`. Light (sekundárny): `--bg #F3F1E8`, `--surface #FFFFFF`, `--text #16251F`.
- Akcent: krieda žltá `#F4D35E` (dark) / `#B98A00` (light). Stavy: odučené `#7BE0A0`, dovolenka `#F4D35E`, PN `#FF8A80`, zrušené `#9FB0A8`, sviatok `#B9A6FF`, extra `#5FD4E0`.
- Typografia: **Fraunces** (soft, `SOFT 100`, `WONK 1`) pre čísla a nadpisy + **Inter** pre text. ⚠️ NEOVĚŘENO latin-ext rovnako ako vyššie.
- Signature: ten istý 7-oblúkový kruh, ale ťahy majú jemnú „kriedovú“ textúru (SVG `feTurbulence` maska) a pri oslave sa „dopíše“ ručne písaný podčiarknutý súčet.
- Polomery väčšie (18/26/36), pohyb o 20 % pomalší a pružnejší (hravosť).

**Odporúčanie:** A pre každodenné použitie aj pre zástupcu (formálnejšie, export vyzerá ako výkaz). B len ak majiteľ chce výraznú osobnosť – rozhodnutie ponechať na ňom.

---

## 4. Anti-patterny (vyhnúť sa)

1. **Červená pre neprítomnosť.** PN/dovolenka nie sú chyba (Gentler Streak). Červená len pre PN ako typ, nikdy pre „chýba“.
2. **Oslava každej drobnosti.** Konfety pri každom ťuknutí devalvujú míľniky (Duolingo: veľké len na míľnikoch).
3. **Farba v ráme.** Farebný tab bar / hlavičky súperia s dátami (Copilot: farba len na dátach).
4. **Viac kariet a skóre.** Oura išla z 5 na 3; nepridávať štvrtú kartu ani nové „skóre“.
5. **Graf bez vety.** Zástupkyňa nemá interpretovať heatmapu – veta a číslo pre mzdy musia byť nad grafom.
6. **Long-press na všetko.** Len pre „Odučené“; Príchod/Odchod a editor musia byť jeden ťuk.
7. **Fade na všetko a dlhé animácie.** Max 500 ms mimo oslavy; rešpektovať `prefers-reduced-motion`.
8. **Čisto čierne pozadie a čisto biely text v dark mode** – oslňuje (Copilot: teplá skoro-čierna, 90 % biela).
9. **Zmena mentálneho modelu pri redizajne** – recenzie Oury ukazujú, že nový vzhľad + iná logika = odpor. Meniť vizuál, nie tok.
10. **Gamifikácia pre zástupcu.** Read-only pohľad bez konfiet, sérií a maskotov – len kruhy, čísla, export.
11. **Farba ako jediný nosič informácie.** Každý stav má aj vzor (šrafa, obrys, bodky) – farboslepí, čiernobiela tlač PDF.
12. **Nestabilné číslice.** Bez `tabular-nums` „skáču“ časy a súčty počas animácie.

---

## 5. Otvorené body

- > ⚠️ NEOVĚŘENO: Apple HIG stránky *Activity rings* a *Charts* sa nepodarilo načítať (obsah prázdny) – pravidlá o stope krúžkov a „vete nad grafom“ sú z bežnej praxe, nie citované.
- > ⚠️ NEOVĚŘENO: hex hodnoty Copilot Money a Amie sú z analýz tretej strany (blakecrosley.com), nie od tímov.
- > ⚠️ NEOVĚŘENO: stránka Whoop „all new home screen“ vrátila 403; fakty z výsledkov vyhľadávania a z brand manuálu PDF.
- > ⚠️ NEOVĚŘENO: haptika v iOS PWA (Safari nepodporuje `navigator.vibrate`) a Badging API pre iOS PWA.
- > ⚠️ NEOVĚŘENO: pokrytie slovenskej diakritiky v Bricolage Grotesque a Fraunces.
- > ⚠️ NEOVĚŘENO: WCAG kontrast navrhnutých stavových farieb.
- Pre Revolut, Clockify, Jibble, Harvest, Timing, Notion Calendar, Athlytic, Apple Health som nenašiel dizajnové zdroje s konkrétnymi technikami – neuvádzam ich techniky.
- Rozhodnutie A vs. B (a či long-press pre „Odučené“) je na majiteľovi.
