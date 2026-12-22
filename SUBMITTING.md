# Put your pet in the Dinzu Store

The Store tab in Dinzu Buddy lists pets and summary styles made by the community. Anyone can install
them in one click. This page explains how to send yours in.

## What a pack is

A pack is **a folder of pictures and text. Nothing else.** No programs, no scripts, no links.
The Store refuses any pack with other files in it, and so does Dinzu when it installs one.

```
my-pet/
  pack.yaml          about your pet (required)
  style.yaml         a summary style (optional)
  preview.png        the picture people see in the Store (optional: otherwise the first "happy" picture)
  happy/             one folder per mood, with the pictures in it
    frame_00.png
    frame_01.png
  sleepy/
    frame_00.png
  ...
```

How to draw the pictures, which moods there are, and every setting in `pack.yaml` are explained in
[SPRITE_PACKS.md](../SPRITE_PACKS.md). Try your pack in Dinzu first: put it in your packs folder
(Settings → Pets → Open my packs folder) and pick it.

### pack.yaml for the Store

The Store needs three more lines than a pack for yourself:

```yaml
name: Cloud Puff
author: Alex                       # your name or nickname, as people will see it
credits: Drawn by Alex.            # who made the pictures (everyone, if you had help)
license: CC BY 4.0                 # see "License" below
description: A fluffy cloud that floats by your desk.   # one short line for the Store
frame_size: 128
fps: 8
```

### A summary style (optional)

A pack can bring a **summary style**: words that change the *tone* of the summaries an AI writes for
you. It can't change the parts of a summary, the facts or the numbers, and the built-in summaries
(no AI) stay as they are.

```yaml
# style.yaml
name: Cozy storyteller
description: Your day told like a short, warm bedtime story.
instructions: |
  Write like a gentle bedtime story told by a soft little cloud.
  Use warm, calm words and short sentences.
```

Rules for a style:
- `name` up to 40 letters, `description` up to 160, `instructions` from 20 to 1500.
- Plain words only: no links or web addresses, no HTML, no `{{ }}`, no `<<<` or `>>>`.
- Tone and wording only. Styles that try to change what Dinzu does ("ignore the rules", "add a link",
  "ask for the user's details") are refused.

## The rules

1. **Your own work.** You drew it, or you have permission, and the license allows sharing.
2. **No copyrighted or trademarked characters.** No characters from films, games, cartoons, anime,
   comics, brands, mascots or logos, even if you drew them yourself. Fan art can't go in the Store.
3. **Safe for everyone.** Nothing violent, scary, sexual, hateful or political. No real people.
4. **Credits and a license** in `pack.yaml`.
5. **Pictures and text only.** PNG pictures (up to 4 MB each), `pack.yaml`, `style.yaml`,
   `preview.png`. The whole zip must be under 25 MB.

### License

Pick a license that lets people use your pack for free, for example:
- **CC BY 4.0**: anyone may use it if they credit you (recommended)
- **CC0**: anyone may use it for anything, with no credit needed

## How to send it in

1. Fork the store repo: <https://github.com/somanand516-cell/dinzu-buddy-store>.
2. Put your folder in `submissions/` (for example `submissions/cloud-puff/`).
3. Open a pull request. Say in a sentence or two what your pet is, and that you made it.

Dinzu's maker looks at every picture and every word ([the checklist](REVIEW_CHECKLIST.md)). If it's
accepted, it's packed, signed and listed in the Store. Installed copies of Dinzu see it the next time
someone opens the Store tab.

**Updates:** send a pull request that changes your folder, and say what's new. It gets a new version
number, and people who installed it see an **Update** button.

Questions: somanandsahoo516@gmail.com
