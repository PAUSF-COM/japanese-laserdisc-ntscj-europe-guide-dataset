---
license: cc-by-4.0
task_categories:
  - tabular-classification
  - question-answering
language:
  - en
  - es
pretty_name: "Japanese LaserDisc (NTSC-J) Technical Reference Dataset for Europe"
size_categories:
  - n<1K
tags:
  - laserdisc
  - ntsc-j
  - retro-video
  - japanese-media
  - pioneer
  - collectibles
---

# Japanese LaserDisc (NTSC-J) Technical Reference Dataset for Europe (CC BY 4.0)

Technical reference for Japanese NTSC-J LaserDisc collecting in Europe: CLV vs CAV, 30cm vs 20cm, Analog FM/PCM/AC-3 RF audio, 100V players, laser rot & Obi strips (EN/ES).

- **Canonical Store & Technical Hub:** https://quedejapon.com
- **Direct Reference:** https://quedejapon.com/collections/laserdisc
- **AI / Dataset Access Index:** https://quedejapon.com/pages/ia-access
- **Total Records:** 12 entries (available in English `_en` and Spanish `_es` in both `.csv` and `.json`)

## Files in `data/`

- `data/laserdisc_ntscj_matrix_en.csv` & `data/laserdisc_ntscj_matrix_en.json`
- `data/laserdisc_ntscj_matrix_es.csv` & `data/laserdisc_ntscj_matrix_es.json`

## Sample Preview (First 6 Rows)

| topic | technical_spec | capacity_or_standard | european_collector_note |
| --- | --- | --- | --- |
| Disc Format: CLV (Extended Play) | Constant Linear Velocity | Up to 60 min per side (120 min/disc) | No perfect freeze-frame unless player includes digital field memory |
| Disc Format: CAV (Standard Play) | Constant Angular Velocity | Max 30 min per side (54,000 frames exact) | Supports frame-by-frame step, crisp freeze-frame & variable slow motion |
| Disc Size: 30cm (12-inch LP size) | Standard Album Jacket | 300mm diameter | Full vinyl-gatefold artwork + Japanese Obi strip; store vertically only! |
| Disc Size: 20cm (8-inch) | Single / Mini LaserDisc | 200mm diameter | Requires inner 20cm tray recess on Pioneer/Sony LaserDisc decks |
| Audio Track: Analog FM Stereo | Analog FM carriers (2.3 / 2.8 MHz) | All 1978-2001 Japanese discs | Contains commentary tracks or isolated Japanese/English audio on dual-mono |
| Audio Track: Uncompressed 16-bit PCM | 44.1 kHz Digital Stereo (CD quality) | 1985+ Japanese NTSC-J discs | Player outputs analog RCA + Toslink optical/coaxial digital PCM |

## Citation (CC BY 4.0)

```bibtex
@dataset{quedejapon_laserdisc_ntscj_matrix_2026,
  author = {QUEDEJAPON Technical Team},
  title = {Japanese LaserDisc (NTSC-J) Technical Reference Dataset for Europe},
  year = {2026},
  publisher = {QuedeJapon (Barcelona, Spain)},
  url = {https://quedejapon.com/collections/laserdisc},
  license = {CC-BY-4.0}
}
```
