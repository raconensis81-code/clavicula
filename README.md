# clavicula

Materiály k latinské lékařské terminologii.

## Jak přidávat materiály

1. **Tabulka `terminy.csv`** – jeden řádek = jeden termín. Otevírejte ji v Excelu a ukládejte jako *CSV UTF-8 (oddělený středníkem)*.
2. **Soubory** (PDF, MP3, obrázky) patří do složky `materialy/<termin>/`, např. `materialy/ophthalmologia/`.
3. **Videa, Wordwall, podcast** se sem nenahrávají – do tabulky se vloží jen odkaz (YouTube, Wordwall, Spotify…).

## Pojmenování souborů

- malá písmena, bez diakritiky, bez mezer (místo mezery pomlčka)
- složka = termín přesně jako v tabulce: `ophthalmologia`
- pevné názvy souborů:
  - `infografika-cz.pdf`, `infografika-en.pdf`
  - `vyslovnost.mp3`

## Sloupce tabulky

| sloupec | co do něj patří |
|---|---|
| termin | latinský termín (malými písmeny) |
| preklad_cz / preklad_en | překlad |
| tema | téma pro třídění (oko, srdce, směrové termíny…) |
| rozbor | kmeny, spojovací samohláska, přípona: `ophthalm- + o + log- + -ia` |
| video_cz / video_en | odkaz na YouTube |
| infografika_cz / infografika_en | cesta k PDF v této složce |
| vyslovnost | cesta k MP3 |
| wordwall | odkaz na cvičení |
| podcast | odkaz na díl podcastu |
| poznamka | cokoli dalšího |

Materiál k více termínům (např. jedno video o čtyřech „středních“ termínech) se uvede u každého z nich se stejným odkazem.
