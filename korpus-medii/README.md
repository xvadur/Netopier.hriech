# Korpus médií

Datované výbery sú určené na analýzu mediálnych podkladov, nie ako úplný archív slovenských médií.

| Zložka | Čo obsahuje |
|---|---|
| [2026-12-18](2026-12-18/) | Päť CSV: zdroje, kandidátne titulky o AI, výber Denníka N a E, video ID a súhrny RSS. |
| [2026-12-20](2026-12-20/) | Deväť CSV: výbery, rovnaké titulky, prekryvy medzi textami, zdroje, skupiny, riziko a použitie, tematický výber, vývoj kanála a článková vzorka Denníka N. |
| [2026-12-31](2026-12-31/) | [Komprimované SQLite](2026-12-31/redakcne-media.sqlite.gz) zachytáva RSS a YouTube o 15:19:14 SEČ. Jeden [skutočne uložený titulkový originál](2026-12-31/youtube-povodiny/) je samostatne a je dohľadateľný z databázy. |

### Otvorenie databázy

Po stiahnutí korpusu spusti z tohto adresára:

```sh
shasum -a 256 -c SHA256SUMS
gzip -dk 2026-12-31/redakcne-media.sqlite.gz
sqlite3 -readonly 2026-12-31/redakcne-media.sqlite
```

Príklad: aktuálne verzie podkladov s výrazom „rozpočet“:

```sql
SELECT z.kind, z.material, z.title, z.url, z.revision, z.locator
FROM intake_fts
JOIN aktualny_intake AS z ON z.id = intake_fts.rowid
WHERE intake_fts MATCH '"rozpočet"'
LIMIT 15;
```

### Ako čítať rozsah

- `intake` má **68 864 riadkov vrátane starších revízií**. `aktualny_intake` necháva len nenahradené revízie; z nich **24 209** sú úseky prepisov YouTube.
- `rss_items` má **20 609** položiek s titulkom a úryvkom. Prekrývajú sa s príjmom v `intake`; počty sa nesčítavajú. `youtube_videos` eviduje **1 157** videí a `youtube_transcripts` má **1 073** záznamov o prepisoch.
- Jeden riadok nie je nutne celý článok, samostatná udalosť ani overený doslovný citát. Na porovnanie použi dátum, URL, druh materiálu, revíziu a lokátor.
- Verejná edícia zachováva všetky riadky zahrnutých dátových súborov. Neobsahuje interné cesty k prameňom, súkromné poznámky, osobnú históriu YouTube ani obsah starších databáz, na ktoré miestny inventár odkazuje.
