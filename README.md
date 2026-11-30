# clavicula

Materiály k latinské lékařské terminologii.

## Tři tabulky

Otevírejte je v Excelu a ukládejte jako *CSV UTF-8 (oddělený středníkem)*.

| soubor | co obsahuje |
|---|---|
| `materialy.csv` | **jeden řádek = jeden materiál** (video, podcast, infografika, cvičení…) se štítky pro filtry |
| `stitky.csv` | seznam povolených štítků pro filtry, s českým a anglickým názvem a popisem |
| `terminy.csv` | slovník termínů: překlad a rozbor |

## Sloupce `materialy.csv`

| sloupec | co do něj patří |
|---|---|
| nazev | název materiálu, jak se zobrazí na webu |
| jazyk | `CZ` nebo `EN` |
| typ | video, podcast, infografika, cvičení, jiné |
| obsah | skloňování a syntax, slovotvorba, slovní zásoba, práce s texty, výslovnost |
| uroven | SŠ a SOŠ, VŠ Bc., VŠ Mgr. a vyšší |
| system | tělní systém, nebo `obecné` |
| obor | anatomie, klinická terminologie, patologie |
| terminy | termíny, kterých se materiál týká |
| odkaz | odkaz (YouTube, Wordwall, Spotify…) nebo cesta k souboru ve složce `materialy/` |
| datum | datum zveřejnění `RRRR-MM-DD`; podle něj se plní novinky na úvodní stránce |
| popis | jedna věta o obsahu |

**Více hodnot v jedné buňce** oddělujte čárkou: `SŠ a SOŠ, VŠ Bc.`
Hodnoty musí přesně odpovídat sloupci `cz` v `stitky.csv`, jinak je filtr nenajde.

## Soubory

- PDF, MP3 a obrázky patří do `materialy/<termin>/`, např. `materialy/ophthalmologia/infografika-cz.pdf`
- malá písmena, bez diakritiky a mezer (místo mezery pomlčka)
- videa, Wordwall a podcast se sem nenahrávají, jen odkaz v tabulce
