# PPT Skill Gallery

A curated collection of high-quality Codex skills for building presentation
decks. Each skill lives in its own installable subdirectory.

## Skills

| Skill | Use it for | Output |
|---|---|---|
| [`spacex-ppt-skill`](spacex-ppt-skill/) | Minimalist black, cinematic roadshow decks inspired by SpaceX-style launch and IPO presentations | HTML, PDF, per-slide PNGs |

![spacex-ppt-skill preview](docs/images/readme-hero-final.png)

## Install

Ask Codex to install a skill subdirectory from this repository, for example:

```text
Install the spacex-ppt-skill subdirectory from https://github.com/ZhanlinCui/ppt-skill-gallary into my local Codex skills folder, then confirm SKILL.md is discoverable.
```

For manual installation, copy the skill folder into your local skills directory:

```text
~/.codex/skills/spacex-ppt-skill
```

## Notes

- The SpaceX-style deck skill renders pixel-perfect HTML slides to PDF and PNGs,
  not editable `.pptx` files.
- The visual style is inspired by cinematic launch decks and is not affiliated
  with SpaceX.
- Install the skill's `requirements.txt` before first use if the Python
  environment does not already have `requests` and `pillow`.
- Pexels API keys are user-local secrets; never commit a real
  `spacex-ppt-skill/scripts/pexels_key.txt`.
