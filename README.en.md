# xhs-note-creator

[中文](README.md) · English

Turn Markdown into a Xiaohongshu cover and a sequence of PNG cards. Want to see the same post in a pencil sketch and a retro palette? Change the theme with `-t` and render to separate folders. No Xiaohongshu login is needed to make the images.

[Theme previews](README.reference.md) · [Sample post](assets/example.md) · [Writing instructions for an assistant](SKILL.md)

## Render the sample

Run either set of commands from the repository root. Both use the same source file and save their output in separate directories.

**Python** can split long posts by measuring the rendered text.

```bash
python -m pip install markdown PyYAML playwright
python -m playwright install chromium
python scripts/render_xhs.py assets/example.md -t sketch -m auto-split -o out/sketch
```

**Node.js** works well when you've already marked page breaks with `---`.

```bash
npm install
npx playwright install chromium
node scripts/render_xhs.js assets/example.md -t retro -m separator -o out/retro
```

Open `cover.png` and `card_1.png` in the output folder. To compare themes alone, use the same script and pagination mode twice, changing only the theme and output directory.

## Write your own cards

Set the cover text in `title` and `subtitle`. In `separator` mode, a line containing `---` in the body starts a new card. For example, you can put a question on one card and a hint on the next.

```markdown
---
title: "Reading a paper"
subtitle: "Before lab meeting"
---

# Take a guess

What's the paper's main claim?

---

# Open the results table

Which row gives the strongest evidence for it?
```

Try `auto-fit` to keep card dimensions fixed or `dynamic` to vary the height. See [STYLES.md](STYLES.md) for the eight themes and [theme CSS](assets/themes) to adjust type and color.

## Optional publishing

You can post the PNGs manually. To use the [Python publisher](scripts/publish_xhs.py), install the [full dependencies](requirements.txt) and set `XHS_COOKIE` locally using [env.example.txt](env.example.txt) as a guide. Keep cookies and `.env` out of Git.

The two-image check below uses the Python output folder and reads your cookie. Keep `--dry-run` to validate only. Removing it attempts to publish, with private visibility by default. Publishing depends on the platform's endpoints and an active session.

```bash
python -m pip install -r requirements.txt
python scripts/publish_xhs.py --dry-run --title "Layout preview" --images out/sketch/cover.png out/sketch/card_1.png
```

For an existing article with images between paragraphs, see [xhs-longform-private-publisher](https://github.com/cnfjlhj/xhs-longform-private-publisher).

This edition comes from [ai-collab-playbook](https://github.com/cnfjlhj/ai-collab-playbook). The [reference guide](README.reference.md) preserves previews, credits and license information from the upstream project, [comeonzhj/Auto-Redbook-Skills](https://github.com/comeonzhj/Auto-Redbook-Skills).
