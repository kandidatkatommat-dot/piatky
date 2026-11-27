# Piatky – odučené piatky a hodiny

Webová appka na evidenciu odučených piatkov (7 vyučovacích hodín, 07:50–14:10).
Ja zapisujem z mobilu alebo PC, zástupca má prehľad len na čítanie.

| Kto | Odkaz |
|---|---|
| Ja (zápis) | https://kandidatkatommat-dot.github.io/piatky/ |
| Zástupca (len prehľad) | https://kandidatkatommat-dot.github.io/piatky/?zastupca |

## Karty
- **Dnes** – príchod, odchod, „Odučené“ jedným ťuknutím, dnešný rozvrh, piatky na doplnenie.
- **Mesiac** – odučené piatky a hodiny, podklad pre výplatu (kopírovať, PDF, CSV), zoznam piatkov.
- **Rok** – súčty za školský rok, mozaika všetkých piatkov, prehľad mesiacov.

## Kde sú dáta
- Všetky zápisy sú v `data.json` v tomto repozitári. Každý zápis = jeden commit, takže história zmien je dohľadateľná.
- Stránka číta `data.json` priamo cez GitHub API, zmenu vidno hneď.

## Prepojenie zariadenia (raz na mobile, raz na PC)
Pri prvom uložení sa appka opýta na kód z GitHubu:
1. GitHub → Settings → Developer settings → Fine-grained tokens → **Generate new token**.
2. Repository access: **Only select repositories** → `piatky`.
3. Permissions → Repository permissions → **Contents: Read and write**.
4. Kód vlož do appky. Uloží sa len v tom zariadení, rozpracovaný zápis sa potom odošle sám.

## Úpravy bez kódu (`data.json`)
- `rozvrh` – hodiny, časy, predmety.
- `volno` – sviatky a prázdniny na piatok. **Jarné prázdniny** doplň podľa kraja.
- `zaciatok`, `koniec` – prvý a posledný piatok školského roka.
