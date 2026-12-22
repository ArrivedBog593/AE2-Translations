# AE2 Translations

A community resource pack that overrides the in-game translations of
[Applied Energistics 2](https://github.com/AppliedEnergistics/Applied-Energistics-2)
for **Minecraft 1.21.1** and **26.1.2**.

It exists because AE2 manages its translations only through Crowdin and does not
accept language Pull Requests. Here, they're welcome — for both the UI text and
the in-game guide.

## Installation

1. Download the `.zip` for your Minecraft version from [Releases](../../releases)
   (do **not** unzip it).
2. Drop it into your `.minecraft/resourcepacks/` folder.
3. In-game: Options → Resource Packs → enable it.
4. Set your in-game language (Options → Language) to the one you want to use.

It's client-side: every player installs it on their own.

## What's included

- **Interface translations** — item, block, tooltip, and GUI text, under
  `assets/ae2/lang/`.
- **The in-game guide** — the AE2 Guide (powered by GuideMe), under
  `assets/ae2/ae2guide/`.
- **The guide screen** — the buttons, recipe titles and settings of GuideMe, the mod
  that shows the guide, under `assets/guideme/lang/`. They apply to the guides of
  every mod that uses it.

Both are per-language and fall back to English for anything not yet translated,
so partial translations are perfectly fine. The Spanish guide (`es_es` and `es_mx`)
is complete.

## Branches

Each Minecraft version has its own branch, named after it: `1.21.1` and `26.1.2`.
The texts of AE2 differ a little between them, so open your Pull Request against the
branch of the version you translated, and against both if the text is in both.

The `en_us.json` files, the English guide pages and the images and structures they show are
in the repository as a **reference** for translators. They are not in the published
pack: the game takes them from the mods themselves.

---

## Contributing: interface text

The language files live in `assets/ae2/lang/<locale>.json` (e.g. `de_de.json`,
`fr_fr.json`, `pt_br.json`). Those of GuideMe are in
`assets/guideme/lang/` and work the same way.

1. Fork the repo and edit or add your locale's file.
2. `assets/ae2/lang/en_us.json` is the **source of truth** for keys and order.
3. **Preserve** the `%s`, `%d`, `%1$d`, `%%` placeholders exactly — you may only
   reorder them to match your language's grammar.
4. Run the ordering script (see below) so your file matches the layout of the
   others.
5. Open a Pull Request.

### The ordering script

`scripts/Reorganize.java` keeps every locale in the **same order** as
`en_us.json`, grouped by concept and separated by blank lines. This makes files
comparable line by line and easy to review.

The file is split into sections, each opened by a `_comment.<section>` key with the
section title. The game ignores those keys; leave them in English.

Run it (no compilation needed, Java 11+):

```
java scripts/Reorganize.java assets/ae2/lang
java scripts/Reorganize.java assets/guideme/lang
```

What it does:

- Treats `en_us.json` as the master and **never modifies it**. Its order and its
  blank-line grouping are the single source of truth.
- Rewrites every other locale to match that exact order and grouping.
- **Fills missing keys**: if your locale lacks a key, the English line is copied
  verbatim into its correct spot as a placeholder for you to translate.
- Keeps stale keys (present in a locale but no longer in `en_us`) grouped at the
  end of the file so they're easy to spot and remove.

To find what still needs translating in any locale, look for lines whose value is
still identical to the English one — those are the untranslated placeholders.

> **Note:** blank lines are valid JSON, so the grouping doesn't affect the game.
> Re-order things by editing `en_us.json` only; the script mirrors it everywhere.

---

## Contributing: the in-game guide

The AE2 Guide is written in Markdown and lives at `assets/ae2/ae2guide/`. In the
mod's own source it sits in a top-level `guidebook/` folder, but in the built jar
(and here) it is mounted at `assets/ae2/ae2guide/`.

### Where translated pages go

Each language goes in a `_<locale>` subfolder that **mirrors the English page
tree**:

```
assets/ae2/ae2guide/getting-started.md              <- English (base)
assets/ae2/ae2guide/ae2-mechanics/channels.md
assets/ae2/ae2guide/_es_es/getting-started.md       <- Spanish (Spain)
assets/ae2/ae2guide/_es_es/ae2-mechanics/channels.md
assets/ae2/ae2guide/_de_de/getting-started.md       <- German
...
```

GuideMe picks the folder matching the player's language and falls back to the
English page when a translated one is missing, so you can translate pages
gradually.

### What to translate inside a page

Guide pages are Markdown with YAML frontmatter and special components. Translate
only the human-readable text:

- **Do translate:** body prose, the frontmatter `title`, and the *visible text*
  of links `[visible text](path.md)`.
- **Do NOT touch:** component tags (`<ItemLink>`, `<GameScene>`,
  `<ImportStructure>`, etc.) and their attributes (`id=`, `src=`, coordinates,
  colors), file paths and anchors inside links, and the frontmatter `parent` and
  `icon` values.

### Do NOT copy the shared assets

Do **not** copy the `assets/` subfolder (the `.snbt` scene structures and `.png`
images) into your `_<locale>` folder. Those files have no text, are shared by all
languages, and are resolved from the base guide. Only the `.md` files are
translated.

---

## Licensing

Except for `pack.png`, this project is released under **CC0 1.0 (public domain)**, matching how AE2
itself licenses its text and translations. The imported base translations come
from AE2's community contributors and are likewise CC0.

Do not add copyrighted assets (e.g., AE2's own textures, models, or logo — those
are CC BY-NC-SA); anything you contribute should be your own work or CC0.

`pack.png` shows the ME Controller with AE2's own texture, which is under
[CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/).

## Publishing

`pack.properties` holds the pack version and the Minecraft version of the branch.

- Pushing the tag `v<pack version>+mc<Minecraft version>` (e.g. `v1.2.0+mc1.21.1`)
  makes a GitHub release with the zip.
- A pushed commit with `[curseforge]` in its message (or `[curseforge beta]`,
  `[curseforge alpha]`) uploads the pack of that branch to CurseForge. Running the
  *Build pack* workflow by hand on a branch, with a release type, does the same.
  A `curseforge-*` tag keeps the same version from being uploaded twice, so do not
  delete those.

The notes come from `changelogs/changelog-<pack version>.md`.
