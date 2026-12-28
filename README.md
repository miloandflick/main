# Milo & Flick

*Little adventures in being alive.*

Milo & Flick is an illustrated comic about childhood, friendship, imagination, and the wonderfully peculiar experience of being alive.

Milo is a thoughtful eight-year-old boy whose mind is always busy. He wants to understand the world, be kind to others, and become a better person, though he sometimes gets a little lost in his own thoughts.

Flick is his mysterious, flame-like companion, visible only to Milo. Together with a growing collection of neighborhood friends, they explore everything from ordinary childhood adventures to the bigger questions of existence.

Sometimes funny. Sometimes touching. Sometimes profound. Sometimes just about a really good stick.

## Creative Direction

Milo & Flick combines the expressive simplicity of traditional newspaper comics with the warmth of contemporary ink-and-watercolor illustration.

- Loose, slightly imperfect black ink outlines
- Simplified character proportions
- Exaggerated facial expressions and body language
- Muted watercolor washes
- Subtle paper texture
- Sparse to atmospheric backgrounds
- Phone-first portrait-oriented panels
- Humor, tenderness, curiosity, and existential wonder

Not every episode needs to communicate a lesson. Sometimes the ordinary experience of being alive is enough.

## Characters

| Character | Description |
|---|---|
| Milo | A kind, introspective eight-year-old with an endlessly active mind. |
| Flick | Milo's mysterious inner companion, playful, curious, and encouraging. |
| Sam | Milo's adventurous best friend who pulls him out of his thoughts and into the world. |
| Penny | An intelligent, competitive classmate who loves accomplishing things. |
| Gus | A quietly pessimistic realist with a dry sense of humor and a soft heart. |
| Daisy | A creative free spirit who delights in the ordinary. |

Each character has their own strengths, vulnerabilities, interests, and peculiarities. No character possesses all the wisdom or all the answers.

## Repository Structure

```text
main/
├── README.md
│
├── characters/
│   ├── milo/
│   │   ├── profile.md
│   │   └── reference.png
│   ├── flick/
│   │   ├── profile.md
│   │   └── reference.png
│   ├── sam/
│   │   ├── profile.md
│   │   └── reference.png
│   ├── penny/
│   │   ├── profile.md
│   │   └── reference.png
│   ├── gus/
│   │   ├── profile.md
│   │   └── reference.png
│   └── daisy/
│       ├── profile.md
│       └── reference.png
│
├── locations/
│   ├── tree/
│   ├── bedroom/
│   ├── neighborhood/
│   ├── schoolyard/
│   ├── creek/
│   └── treehouse/
│
├── style/
│   ├── guidelines.md
│   ├── palette.png
│   └── references/
│
├── episodes/
│   └── 0001-the-wise-tree/
│       ├── episode.yaml
│       ├── 01.png
│       ├── 02.png
│       └── 03.png
│
├── collections/
│
├── branding/
│   ├── logos/
│   └── banners/
│
├── website/
│   ├── templates/
│   ├── styles/
│   ├── scripts/
│   └── assets/
│
├── scripts/
│   ├── build.py
│   ├── validate.py
│   └── optimize.py
│
└── .github/
    └── workflows/
        └── deploy.yml
```

## Directory Responsibilities

| Directory | Purpose |
|---|---|
| `characters/` | Character biographies, personality traits, visual references, expressions, and poses. |
| `locations/` | Recurring environments and their visual reference material. |
| `style/` | Artistic guidelines, color palettes, lettering conventions, and generation references. |
| `episodes/` | Original comic panels and structured episode metadata. |
| `collections/` | Curated groupings of episodes for thematic collections and future books. |
| `branding/` | Publication logos, banners, icons, and promotional artwork. |
| `website/` | Website templates, stylesheets, scripts, and supporting assets. |
| `scripts/` | Content validation, image optimization, website generation, and publishing utilities. |
| `.github/workflows/` | Automated build and deployment workflows. |

## Episode Structure

Each episode occupies its own directory and contains its original artwork alongside a YAML metadata file.

Episode directories follow the naming convention:

```text
NNNN-episode-title/
```

Panels are numbered sequentially in reading order:

```text
01.png
02.png
03.png
```

An episode may contain a single panel or multiple panels.

### Example Metadata

```yaml
id: "0001"
title: The Wise Tree
published: null
status: draft

characters:
  - milo
  - flick

location: tree

tags:
  - humor
  - contemplation
  - wonder

panels:
  - image: 01.png
    description: Milo sits beneath a tree with Flick.
    dialogue:
      - speaker: milo
        text: Do you ever feel like the tree knows more than we do?

  - image: 02.png
    description: Flick smiles.
    dialogue:
      - speaker: flick
        text: Almost certainly.

  - image: 03.png
    description: Milo holds his forehead and smiles.
    dialogue:
      - speaker: milo
        text: That's comforting and insulting.
```

Dialogue and visual descriptions are preserved independently of the artwork to support accessibility, search, translation, and future publishing formats.

## Artwork Specifications

| Property | Guideline |
|---|---|
| Orientation | Portrait |
| Aspect ratio | 2:3 preferred |
| Master resolution | 1024 × 1536 pixels or higher |
| Master format | PNG |
| Web format | Optimized WebP |
| Composition | One self-contained panel per image |
| Dialogue | Large, readable, hand-lettered speech bubbles |
| Episode length | Flexible, typically one to six panels |

Original artwork should be preserved independently of generated website assets.

## Publishing Architecture

The repository serves as the canonical source for all creative content. Publishing platforms are treated as different presentations of that content.

```text
Creative Repository
        |
        v
  Build & Optimize
        |
        +-- Static Website
        +-- RSS Feed
        +-- Newsletter Assets
        +-- Social Media Assets
        +-- Printed Collections
```

The website will be generated automatically using GitHub Actions and deployed to GitHub Pages.

The build process is intended to:

1. Discover and validate episode metadata.
2. Select episodes eligible for publication.
3. Optimize original artwork for web delivery.
4. Generate individual episode pages.
5. Generate chronological archives and character pages.
6. Generate navigation and RSS feeds.
7. Deploy the resulting static website.

Generated website files are build artifacts rather than canonical creative content.

## Website

The planned website will provide a simple, mobile-friendly reading experience.

- Latest episode
- Chronological archive
- Previous and next episode navigation
- Random episode discovery
- Character profiles
- Thematic collections
- Search
- RSS subscription

## Creative Principles

- Let the characters be children first.
- Allow wisdom to emerge naturally from their experiences.
- Preserve the freedom to be funny, silly, tender, or profound.
- Avoid turning every story into a moral lesson.
- Leave room for silence, mystery, and imagination.
- Keep the nature of Flick open to interpretation.
- Keep adults primarily offscreen.
- Treat every character with affection, including their imperfections.
- Value enjoyment as much as accomplishment.

## Project Status

Milo & Flick is currently in early creative development.

Character designs, visual guidelines, recurring environments, episode conventions, and publishing infrastructure are being established.

## Author

Created by Michael Collins in creative collaboration with artificial intelligence.

---

*There is a little wonder in everything, if we remember to look.*
