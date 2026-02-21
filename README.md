# Pi CMO Skill

A production-grade Chief Marketing Officer skill for [pi](https://github.com/badlogic/pi-mono) that provides:

- First-run business onboarding and calibration
- Positioning + messaging architecture
- GTM and channel strategy
- 30/60/90 execution planning
- KPI + attribution design
- Experiment-led growth loops
- Playbooks for B2B SaaS, PLG, launch, content, and ecommerce

## Install

### Option A: Download ZIP release

1. Download the latest `cmo-vX.Y.Z.zip`
2. Unzip
3. Copy the `cmo` folder to:

```bash
~/.pi/agent/skills/
```

Expected final path:

```bash
~/.pi/agent/skills/cmo/SKILL.md
```

### Option B: Clone from Git

```bash
git clone <your-repo-url> ~/tmp/pi-cmo-skill
mkdir -p ~/.pi/agent/skills
cp -R ~/tmp/pi-cmo-skill/cmo ~/.pi/agent/skills/
```

## Verify install

```bash
ls ~/.pi/agent/skills/cmo
```

You should see `SKILL.md`, plus `templates/`, `playbooks/`, `references/`, `checklists/`, and `profiles/`.

## Use

In pi:

```bash
/skill:cmo build a 90-day GTM plan for our product
```

On first run, the skill asks a mandatory full business intake.

## Versioning and releases

Use semantic versions and tags:

```bash
git tag v2.0.0
git push origin main --tags
```

Then create a GitHub Release from the tag and attach the ZIP.

## Integrity (optional)

Publish SHA-256 checksum with each release:

```bash
shasum -a 256 cmo-vX.Y.Z.zip
```

## License

MIT
