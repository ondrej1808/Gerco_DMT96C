# Gerco DMT 96 C — Documentation

The **DMT 96 C** (two-point controller with real-time programming) from DOLD/Gerco Technik GmbH — no longer manufactured since 2004.

This repository contains the original German source material and its English and Czech translations.

## Repository contents

| File | Description |
|---|---|
| `DMT96C21161.pdf` | Original German manual (Betriebsanleitung), 30 pages, program version 21161 |
| `DMT96C21161_EN.tex` / `.pdf` | English translation of the manual (LaTeX source + compiled PDF) |
| `DMT96C21161_CZ.tex` / `.pdf` | Czech translation of the manual (LaTeX source + compiled PDF) |
| `DMT96C21161_EN.md` | English translation of the manual in Markdown format |
| `DMT96C21161_CZ.md` | Czech translation of the manual in Markdown format |
| `DMT96C_nicht_lieferbar.pdf` | Original short notice "DMT 96 C no longer available" (DE/EN/FR) |
| `DMT96C_nicht_lieferbar_CZ.tex` / `.pdf` | Same notice with an added Czech block (LaTeX source + PDF) |
| `DMT96C_nicht_lieferbar.md` | Same notice (DE/EN/FR/CZ) in Markdown format |

## Note on translation accuracy

`DMT96C21161.pdf` is a scanned document with no text layer — the text was transcribed visually, page by page. Codes shown on the device display (e.g. `CodE`, `S.Pt`, `tu.c`) and parameter names were kept in their original form; only the explanatory text was translated.

The EN and CZ manuals are paginated to match the German original 1:1 (same section/table on the same page number where possible), with the original figures (nameplate, terminal connection plan, optimization graphs, process flow diagram) embedded at the corresponding position, and keypad-style icons used for button references (▲, ▼, Soll, P, Tag, Zeit, Tune, Start/Stop) to match the look of the original.

One value (factory setting of parameter `SP.3` in the configuration level) is partially illegible in the scanned original due to a handwritten annotation — the transcribed value "230 °C" should be verified against the physical device or a cleaner copy of the manual before use.

*(technische Änderungen vorbehalten! / technical and functional changes reserved / technické a funkční změny vyhrazeny)*
