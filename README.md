# Instagram Content Agent

An autonomous content studio for Instagram. An AI agent plans, writes, designs and fact-checks posts ahead of time and delivers them to a private studio. Posts that pass every check can be approved and scheduled automatically; anything doubtful waits for a person.

> **Status:** in production against a real Instagram Business account.
> **Source:** this repository is a showcase. The engine itself is private. See [Licence](#licence) and [Contact](#contact).

The screenshots and artwork here use an invented property brand with drawn artwork. In production the posts carry the business's own brand and photographs.

---

## New in this version

- **A new look for the posts:** bold type, full-bleed covers and calmer inside slides.
- **Three headlines per post.** Each takes a different angle; the strongest is used, the others stay one click away, and the owner's picks shape later ones.
- **A feed preview** of how the profile will look once upcoming posts are out.
- **A redesigned studio:** one viewer for previewing and editing, a calendar with thumbnails, and an activity log in plain English.
- **A post every other day,** planned ahead without being asked.
- **Optional automatic approval,** with a single switch to turn it off.

| Before | Now |
|---|---|
| ![The earlier studio](images/before-this-week.png) | ![The studio now](images/studio-this-week.png) |

## What it does

| Stage | What happens |
|---|---|
| **Plan** | A scheduled agent chooses topics and formats ahead of time, avoiding anything repeated from recent posts. |
| **Research** | Claims are taken from recorded sources, with where they came from and when they were checked. |
| **Write** | Competing headlines and a caption for each post, checked against the recorded facts. |
| **Design** | Carousels rendered programmatically from a design system, using real photography where it exists. |
| **Inspect** | Every rendered slide is measured before it is delivered: text collisions, contrast, cropping, soft or dark photographs. Problems are repaired; posts that still fail are held back. |
| **Approve** | By a person, or automatically when every check passes. |
| **Publish** | Posts go out through the Instagram Graph API at their time, with a full audit trail. |

## Sample output

**A photo-led carousel**

![Photo-led carousel](images/carousel-photo-led.png)

**A type-led carousel**

![Type-led carousel](images/carousel-type-led.png)

## The studio

A small web app the agent delivers into and the owner works in, protected by single sign-on.

**See the profile before it happens**

![Feed preview](images/studio-feed.png)

**Preview, choose a headline, edit and approve in one place**

![Post preview](images/studio-post-preview.png)

**Everything on a calendar**

![Calendar](images/studio-calendar.png)

**What happened, and what needs you**

![Activity](images/studio-activity.png)

## How it fits together

```mermaid
flowchart LR
    A[Scheduled AI agent] --> B[Plan, research, write]
    B --> C[Design and render]
    C --> D[Automatic<br/>visual inspection]
    D -->|fails| F[Repair or hold back]
    F --> C
    D -->|passes| E[(Studio)]
    E --> G{Every check passed<br/>and automatic is on?}
    G -->|yes| H[Publisher]
    G -->|no| O[Owner decides]
    O -->|approve| H
    O -->|request changes| C
    H --> J[Instagram Graph API]
    H --> K[Audit log]
```

The agent and the publisher are deliberately separate. The agent delivers posts; it holds no Instagram credentials and cannot change the approval rules.

## Design principles

- **Autonomy is a switch the owner holds.** With it off, nothing publishes without a person. With it on, only posts that pass every check go out by themselves.
- **Fail safe.** A failed or missing check, or a changed post, waits for the owner. A single switch stops all publishing.
- **Never invent facts.** Numbers, dates and rules must come from a recorded source.
- **Measure, don't trust.** Quality is checked on the rendered pixels.
- **Everything is auditable.** Every version, approval, schedule change and publish attempt is logged.
- **Rehearse before going live.** The publish path was exercised end to end against a test account before it touched a real one.

## Built with

- **Claude** for planning, research, writing and judgement, run as a scheduled cloud routine
- **Python** for the design system, rendering and quality inspection
- **TypeScript** on **Cloudflare Workers**, **D1** and **R2** for the studio, approvals and publishing
- **Instagram Graph API** for publishing
- Over 380 automated tests across the engine and the studio

## Licence

Copyright © All rights reserved.

The images and text in this repository may be shared with attribution for the purpose of reviewing this project. The software it describes is proprietary and is not licensed for use, copying, modification or distribution.

## Contact

Interested in the system, a licence, or a similar build? Get in touch through my GitHub profile: [github.com/DadoCode](https://github.com/DadoCode).
