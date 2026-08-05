# photo-skills

Reusable Codex skills for photographic and editorial image transformations.

## Included skill

### Torn Cartoon Window

Transforms a supplied photograph into a tactile virtual-real composition: one natural torn or peeled paper opening reveals a coordinated hand-drawn 2D cartoon world underneath.

The skill preserves the real photograph outside the tear, anchors the opening to a photo-specific contour or structure, and uses believable paper fibers, thickness, curl, wrinkles, and contact shadows.

## Install

Clone this repository:

```bash
git clone https://github.com/1173206772/photo-skills.git
```

Copy the skill into your personal Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R photo-skills/skills/torn-cartoon-window ~/.codex/skills/
```

Restart Codex if the skill does not appear immediately.

## Usage

Attach a photograph and ask:

```text
Use $torn-cartoon-window to tear a natural opening in this photo and reveal a coordinated cartoon world underneath.
```

The skill works best when the photograph contains a strong visual hook such as a pose, road, ridge, cloud, shadow, wheel, window, sign, facade, or motion line.

## Repository structure

```text
skills/
└── torn-cartoon-window/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    └── references/
        └── tear-system.md
```

