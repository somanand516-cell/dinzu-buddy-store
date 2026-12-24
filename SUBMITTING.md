# Put your pet in the Dinzu Store

The Store tab in Dinzu Buddy lists pets, summary styles, speech bubble styles and sayings made by the
community. Anyone can install them in one click. This page explains how to send yours in.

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

## A bubble style (a pack of its own)

A **bubble style** changes how your pet's speech bubble looks: colours, shape, border and a small
sticker. It comes in its own folder, without pictures or a `pack.yaml`, and needs a `preview.png`
(a picture of the bubble, up to 512 KB).

```
candy-stripe/
  bubble.yaml
  preview.png
```

```yaml
# bubble.yaml
name: Candy stripe
description: A pink, sweet bubble with a candy on top.
author: Alex
credits: Made by Alex
license: CC BY 4.0
fill: ["#FFF3F8", "#FFE0EE"]     # one colour, or two for a soft gradient (top, bottom)
border: "#E0559A"
text: "#4A1E36"                  # must be easy to read on the fill: Dinzu checks it
width: 2.5                       # border width, 1 to 5
shape: corners                   # round, pill, cloud, hex, egg, corners or fold
corners: [18, 18, 18, 6]         # only for corners: top-left, top-right, bottom-right, bottom-left (0-30)
radius: 16                       # only for round (4-30)
pen: dash                        # solid, dash, dot, gradient or airmail
sticker: "🍬"                    # up to 4 characters on the top edge ("" = none)
sticker_at: right                # right, center or left
tail: point                      # point or bubbles
font: ""                         # "", mono or serif
extras: [stars]                  # up to 3 of: stars, ink, tape, scroll, ears, cap, fizz, crack, battery, book, nori
glow: ""                         # a soft glow colour ("" = none)
shadow: ""                       # a second outline just under it ("" = none)
```

Only these settings, with these values. Colours look like `"#FFAA00"`. The text colour must stand out
from the fill (a contrast of 4.5 or more), so every bubble stays easy to read.

## Sayings (a pack of its own)

**Sayings** give your pet new words for its friendly moments: hellos, cheers, break reminders. They
come in their own folder with a `sayings.yaml` and a `preview.png`.

```yaml
# sayings.yaml
name: Pirate talk
description: Your pet talks like a friendly pirate. Arr!
author: Alex
credits: Written by Alex
license: CC BY 4.0
lines:
  morning:
    - "Ahoy, {name}! A fine morning to set sail."
  cheering:
    - "45 minutes of {what}! Shiver me timbers!"
```

The moments you can write for (you don't need all of them; the others keep Dinzu's usual words):
`morning`, `afternoon`, `evening`, `welcome` (back after a while), `night` (it's late), `cheering`
(45 minutes of focus), `party` (weekly goal reached), `focus_done` (the focus timer ended: suggest a
break), `stretching` (50 minutes without a break: suggest a stretch), `stretch_ok` (you said Okay! to a
stretch), `hungry` (lunch time) and `worried` (a long time of videos: gently suggest a break).

Rules for sayings:
- Up to 10 lines a moment, each 3 to 60 letters, one line each.
- `{name}` is the person's name (it disappears when they haven't set one). `{what}` (coding,
  studying...) only in `cheering`. Nothing else in `{ }`.
- Plain words: no links, no markup, no `< > &`.
- Kind and true to the moment: a stretch line suggests a stretch, a late-night line suggests rest.
- Messages that must stay true (Dinzu isn't looking at a private window, a summary is ready, the AI
  budget, "I'll ask again in 10 minutes") can't be changed, so they aren't on the list.

## The rules

1. **Your own work.** You drew it, or you have permission, and the license allows sharing.
2. **No copyrighted or trademarked characters.** No characters from films, games, cartoons, anime,
   comics, brands, mascots or logos, even if you drew them yourself. Fan art can't go in the Store.
3. **Safe for everyone.** Nothing violent, scary, sexual, hateful or political. No real people.
4. **Credits and a license** in `pack.yaml` (or `bubble.yaml` / `sayings.yaml`).
5. **Pictures and text only.** PNG pictures (up to 4 MB each), `pack.yaml`, `style.yaml`,
   `bubble.yaml`, `sayings.yaml`, `preview.png`. The whole zip must be under 25 MB.
6. **One kind of thing per pack**: a pet (maybe with a summary style), or a bubble style, or sayings.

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
