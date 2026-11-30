# clavicula

Materiály k latinské lékařské terminologii.

## Tabulky

Otevírejte je v Excelu a ukládejte jako *CSV UTF-8 (oddělený středníkem)*.

| soubor | co obsahuje |
|---|---|
| `materialy.csv` | **jeden řádek = jeden materiál** (video, podcast, infografika, cvičení…) se štítky pro filtry |
| `stitky.csv` | seznam povolených štítků pro filtry, s českým a anglickým názvem a popisem |
| `terminy.csv` | slovník termínů: překlad a rozbor |
| `rady.csv` | řady (dlaždice na úvodní stránce): název a podtitul CZ/EN, ikona, barva, pořadí |

## Sloupce `materialy.csv`

| sloupec | co do něj patří |
|---|---|
| id | krátký název bez diakritiky, např. `ophthalmologia-video`; **CZ a EN verze téhož materiálu mají stejné id** |
| nazev | název materiálu, jak se zobrazí na webu |
| rada | id řady z `rady.csv`; prázdné = materiál mimo řady |
| jazyk | `CZ` nebo `EN` |
| typ | video, podcast, infografika, cvičení, jiné |
| obsah | skloňování a syntax, slovotvorba, slovní zásoba, etymologie, práce s texty, výslovnost |
| uroven | SŠ a SOŠ, VOŠ a VŠ Bc., VŠ magisterské (MUDr.) |
| soustava | tělní soustava, nebo `obecné` |
| obor | anatomie, klinická terminologie, farmaceutická terminologie |
| terminy | termíny, kterých se materiál týká |
| odkaz | odkaz (YouTube, Wordwall, Spotify…) nebo cesta k souboru ve složce `soubory/` |
| nahled | obrázek pro novinky (u YouTube není potřeba, náhled se vezme automaticky) |
| datum | datum zveřejnění `RRRR-MM-DD`; podle něj se plní novinky na úvodní stránce |
| popis | jedna věta o obsahu |

## Pravidla pro štítky

- **Více hodnot v jedné buňce** oddělujte čárkou: `SŠ a SOŠ, VOŠ a VŠ Bc.`
- Hodnoty musí přesně odpovídat sloupci `cz` v `stitky.csv`, jinak je filtr nenajde.
- **Úroveň** = pro koho je materiál primárně určen, **nejvýš 2 hodnoty**. Když se zaškrtne všechno, filtr přestane fungovat.

## Soubory

- PDF, MP3 a obrázky patří do složky `soubory/`, pojmenované podle id: `ophthalmologia-infografika-cz.pdf`
- malá písmena, bez diakritiky a mezer (místo mezery pomlčka)
- videa, Wordwall a podcast se sem nenahrávají, jen odkaz v tabulce
