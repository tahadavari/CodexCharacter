<div align="center">

# CodexCharacter

**پهلوانان · Pahlevanan**

Five animated companions from the Iranian television series, adapted as pixel-art pets for the Codex desktop app.

[Download the collection](downloads/pahlevanan-codex-pets.zip) · [Installation](#installation) · [فارسی](#نصب-به-فارسی) · [Contributing](#contributing)

![Five Codex pets in a row: Pourya Vali, Eskandar Khan, Safi, Yavar, and Mofrad](previews/lineup.png)

</div>

## Meet the characters

| Pet | Character | Preview |
| :-- | :-- | :-- |
| <img src="previews/pourya-vali/idle.gif" width="100" alt="Pourya Vali animated idle"> | **پوریای ولی · Pourya Vali** <br> The composed blacksmith and zoorkhaneh master in his lavender robe. | [Package](packages/pourya-vali) · [All animations](previews/pourya-vali/all-states.mp4) · [Look loop](previews/pourya-vali/look-loop.gif) |
| <img src="previews/eskandar-khan/idle.gif" width="100" alt="Eskandar Khan animated idle"> | **اسکندرخان · Eskandar Khan** <br> The stern city watch commander with gold feathers and a crimson cape. | [Package](packages/eskandar-khan) · [All animations](previews/eskandar-khan/all-states.mp4) · [Look loop](previews/eskandar-khan/look-loop.gif) |
| <img src="previews/pahlevan-safi/idle.gif" width="100" alt="Pahlavan Safi animated idle"> | **پهلوان صفی · Pahlavan Safi** <br> The broad-shouldered felt maker with a wine-red sash and a distinctive left-arm marking. | [Package](packages/pahlevan-safi) · [All animations](previews/pahlevan-safi/all-states.mp4) · [Look loop](previews/pahlevan-safi/look-loop.gif) |
| <img src="previews/pahlevan-yavar/idle.gif" width="100" alt="Pahlavan Yavar animated idle"> | **پهلوان یاور · Pahlavan Yavar** <br> Pourya’s blacksmith apprentice, recognizable by his teal tunic and olive pendant. | [Package](packages/pahlevan-yavar) · [All animations](previews/pahlevan-yavar/all-states.mp4) · [Look loop](previews/pahlevan-yavar/look-loop.gif) |
| <img src="previews/pahlevan-mofrad/idle.gif" width="100" alt="Pahlavan Mofrad animated idle"> | **پهلوان مفرد · Pahlavan Mofrad** <br> The quick-witted barber with a sweeping forelock and a yellow-and-red outfit. | [Package](packages/pahlevan-mofrad) · [All animations](previews/pahlevan-mofrad/all-states.mp4) · [Look loop](previews/pahlevan-mofrad/look-loop.gif) |

Each pet supports nine animation states and 16 cursor-facing looks. The lossless WebP atlas contains 73 occupied frames in the native v2 layout.

## Installation

Use a version of the Codex desktop app that supports custom pets with v2 sprite sheets.

1. [Download the collection ZIP](downloads/pahlevanan-codex-pets.zip) and extract it. For one character, use the matching folder in [`packages/`](packages/).
2. Copy the desired character folders into your Codex `pets` directory. Create that directory if needed. If `CODEX_HOME` is set, use its `pets` subdirectory.

   | Platform | Default pets directory |
   | :-- | :-- |
   | Windows | `%USERPROFILE%\.codex\pets` |
   | macOS or Linux | `~/.codex/pets` |

3. Check that each character folder contains both files, as in the example below. Keep the existing folder name for a stable pet ID.
4. Open **Settings → Pets** in Codex and select a character. Reopen Codex if the new folder has yet to appear.

```text
pets/
└── pourya-vali/
    ├── pet.json
    └── spritesheet.webp
```

## نصب به فارسی

<div dir="rtl">

۱. [فایل ZIP مجموعه](downloads/pahlevanan-codex-pets.zip) را دانلود و استخراج کن. برای نصب تکی، پوشهٔ شخصیت را از [بخش بسته‌ها](packages/) بردار.

۲. پوشهٔ شخصیت را با هر دو فایل <code>pet.json</code> و <code>spritesheet.webp</code> داخل پوشهٔ پت‌های Codex کپی کن. مسیر پیش‌فرض در ویندوز <code dir="ltr">%USERPROFILE%\.codex\pets</code> و در مک یا لینوکس <code dir="ltr">~/.codex/pets</code> است. اگر <code>CODEX_HOME</code> را تنظیم کرده‌ای، از پوشهٔ <code>pets</code> داخل همان مسیر استفاده کن.

۳. در Codex به **Settings → Pets** برو و شخصیت را انتخاب کن. اگر تازه فایل‌ها را کپی کرده‌ای و پت در فهرست نیست، برنامه را یک‌بار ببند و باز کن.

</div>

## Contributing

New characters are welcome. Use original artwork or references you have permission to publish, and credit the character and visual sources in your PR.

1. **Fork the repository.** Create a branch such as `pet/your-character`.
2. **Build the sprite sheet.** Start with a canonical full-body sprite and use it as the reference for each animation. The [official `hatch-pet` skill](https://github.com/openai/skills/tree/main/skills/.curated/hatch-pet) documents the base workflow. For this collection, use the newer v2 contract below, including both look rows.
3. **Package the pet.** Add `packages/<pet-id>/pet.json` and `packages/<pet-id>/spritesheet.webp`. Use a unique lowercase, hyphenated ID matching the folder name. Follow the [existing manifest](packages/pourya-vali/pet.json) and set `spriteVersionNumber` to `2`.
4. **Add previews.** Put `idle.gif` and `all-states.mp4` in `previews/<pet-id>/`. Add a character row to this README. Include a contact sheet or a look-loop preview in the PR so reviewers can check the complete atlas.
5. **Validate and test.** Run the official v2 atlas validator against the final WebP. Check every frame for clipping, transparent padding, direction, stable scale, clean outlines, and a consistent costume. Watch the animation and look loops. Install the package locally and record the Codex version and what you were able to test.
6. **Open a Pull Request.** Push your branch to your fork, then open a PR against [`tahadavari/CodexCharacter:main`](https://github.com/tahadavari/CodexCharacter/compare). Include a short character summary, preview, source credits, validation result, and local test notes.

<div dir="rtl">

برای اضافه کردن شخصیت، مخزن را Fork کن، بسته و پیش‌نمایش را طبق ساختار بالا اضافه کن و پس از اعتبارسنجی یک PR به شاخهٔ <code>main</code> بفرست. تصویر یا ویدیوی پت، منبع طرح و نتیجهٔ نصب آزمایشی را در توضیحات PR بگذار.

</div>

<details>
<summary>V2 sprite sheet contract</summary>

Use a transparent **1536 × 2288** lossless WebP with **8 columns × 11 rows** and **192 × 208** pixel cells. Fill each row from the left. The 15 unused cells must be completely transparent.

| Zero-based row | State | Frames |
| --: | :-- | --: |
| 0 | Idle | 6 |
| 1 | Run right | 8 |
| 2 | Run left | 8 |
| 3 | Wave | 4 |
| 4 | Jump | 5 |
| 5 | Failed | 8 |
| 6 | Waiting | 6 |
| 7 | Active work | 6 |
| 8 | Review | 6 |
| 9 | Looks clockwise from up through down-right | 8 |
| 10 | Looks clockwise from down through up-left | 8 |

Look directions increase by 22.5° clockwise from straight up. Row 9 uses `0°–157.5°`, and row 10 uses `180°–337.5°`. Match the resting silhouette and keep the body planted as the gaze changes.

</details>

## Credits

The characters are from *Pahlevanan*, produced by Saba Animation Center and Harekat-e Kelidi. This collection is an unofficial fan adaptation of the series for Codex. [Studio project page](https://harekatekelidi.com/%D9%85%D8%AC%D9%85%D9%88%D8%B9%D9%87-%D9%BE%D9%87%D9%84%D9%88%D8%A7%D9%86%D8%A7%D9%86/) · [iFilm’s series feature](https://en.ifilmtv.ir/Iran/Content/45414/)
