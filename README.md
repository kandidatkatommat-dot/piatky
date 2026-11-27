# Piatky – výkaz odučených hodín

Malá webová appka (jedna stránka, bez servera) na evidenciu odučených piatkov.
Učiteľ zapisuje z mobilu, nadriadený len otvorí odkaz a vidí, koľko piatkov a hodín je odučených.

## Ako to funguje
- Všetky údaje sú v `data.json` v tomto repozitári. Každý zápis je commit, takže **história zmien** je dohľadateľná.
- Stránka číta `data.json` cez GitHub API, takže zmenu vidno okamžite (nečaká sa na nový build Pages).
- Zápis funguje len v **režime učiteľa**: v pätičke stránky klikni na „Režim učiteľa“ a vlož fine-grained token.

## Token pre režim učiteľa (raz na zariadenie)
1. GitHub → Settings → Developer settings → Fine-grained tokens → **Generate new token**.
2. Repository access: **Only select repositories** → `piatky`.
3. Permissions → Repository permissions → **Contents: Read and write**.
4. Token vlož do appky. Uloží sa len v prehliadači toho zariadenia.

## Stavy piatku
| Stav | Význam |
|---|---|
| Odučené | všetkých 7 hodín (alebo len vybrané = čiastočne) + prípadné hodiny navyše |
| Dovolenka | dovolenka |
| PN / OČR | práceneschopnosť, ošetrovanie člena rodiny |
| Odpadlo | vyučovanie odpadlo zo strany školy (akcia, výlet…) |
| Sviatok / prázdniny | predvyplnené v `data.json` → `volno` |

## Úpravy bez kódu (v `data.json`)
- `rozvrh` – hodiny, časy a predmety (aktuálne hodiny 2–8, 07:50–14:10).
- `volno` – sviatky a prázdniny pripadajúce na piatok. **Jarné prázdniny** závisia od kraja, doplň ich podľa svojej školy.
- `zaciatok`, `koniec` – prvý a posledný piatok školského roka.

## Pre nadriadeného
- **Kopírovať** – hotová veta pre mzdovú učtáreň.
- **Výkaz / PDF** – tlačový výkaz s podpismi.
- **CSV** – za mesiac alebo za celý rok (otvorí sa v Exceli).
- **Odkaz** – priamy odkaz na konkrétny mesiac (`…/#2026-11`).
- „Uzavretý“ mesiac = učiteľ potvrdil, že údaje sú finálne.
