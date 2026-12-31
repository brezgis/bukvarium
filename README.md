<div align="center">

# БУКВАРИУМ

This is Conway's Game of Life, except that the cells are Cyrillic letters.

**Watch it at [automata.brezgis.com](https://automata.brezgis.com).**

<img src="screenshots/demo.webp" alt="Zooming in on colonies of coloured Cyrillic letters and drawing new ones, with teal ghosts where letters used to be" width="100%">

</div>

The rule is plain B3/S23 on an infinite plane. Every live cell is a 7×9 pixel letter, coloured by its phonetic
class. A newborn cell inherits the letter of one of its three parents and a survivor keeps its own, so lineages
spread and cluster like colonies. In the side panel, a *радиола* plays four songs almost-after-Аквариум about
the plane itself.

The name is *буква* (letter) plus *Аквариум* (the Leningrad band). The palette comes from the ZX Spectrum and the
drop shadows from Minecraft.

## The rule

- **Birth.** A dead cell with exactly three live neighbours comes alive. It takes the letter of one of the three, at random.
- **Survival.** A live cell with two or three neighbours stays, and anything else dies.
- **Colour.** The colour is the letter's phonetic class. Vowels are yellow, voiced consonants red, voiceless ones cyan, sonorants green, and the signs (Ь Ъ) magenta.
- **Afterglow.** When a letter dies, its glyph lingers as a teal phosphor ghost and fades out over about a second, so moving things leave trails like on an old CRT.
- **The plane is (almost) infinite.** The world is stored as 64×64 tiles and only tiles with something alive in them are computed. Gliders leave the screen and keep going, out to ±4096 cells. A fresh 480×300 soup is seeded at start, and every 32×32 chunk the camera reaches for the first time is seeded too (deterministically from the seed), so panning never runs out of world.

## Controls

| Action | How |
|---|---|
| draw letters, or erase | click or drag (starting on a live cell erases) |
| pan | right-button, middle-button or shift + drag, or the arrow keys |
| zoom | mouse wheel, `+` / `−`, or the **масштаб** button |
| pause · step | `space` · `N` or `.` |
| new soup · clear | `R` or **сброс** · **очистить** (clearing also stops auto-seeding) |
| language | **РУС / ENG** in the header |
| help | **?** in the header |

`?seed=N` opens a reproducible world, `?warp=N` fast-forwards N generations, `?lang=en` starts in English, and
`?help` opens the help.

## Радиола

<p align="center"><img src="screenshots/radiola.png" alt="The radiola panel, with a pixel cover and karaoke lines" width="260"></p>

There are four songs *почти по мотивам Аквариума*, written for this page and about it.

1. **Кардиограмма буквы Ж** — after «Кардиограмма» (*Табу*, 1982)
2. **Под небом чёрным** — after «Город золотой» (*Десять стрел*, 1986)
3. **Алфавит мёртв** — after «Рок-н-ролл мёртв» (*День серебра*, 1984)
4. **Б3 / С23** — after «2-12-85-06» (*Дети декабря*, 1985) — the rule as a phone number

The lyrics were written here. The recordings were generated with Suno and the covers with GPT Image, from the
prompts in [`radiola_suno.md`](radiola_suno.md). The karaoke lines are timed from the recordings with
faster-whisper, and they follow the language toggle.

<br clear="all">

## Run it

The whole app is `index.html`, with no dependencies and nothing to build. You can open it in a browser, but the
radiola needs the page served over HTTP so that the browser will stream the MP3s.

```sh
git clone https://github.com/brezgis/bukvarium.git
cd bukvarium
python3 -m http.server 8080
# open http://localhost:8080
```

## Credits and licence

Code, lyrics, recordings and covers alike are [MIT licensed](LICENSE). Take it, fork it, remix it.

It was made by [Anna Brezgis](https://github.com/brezgis), bowing to Conway, von Neumann, Gardner, and БГ.
