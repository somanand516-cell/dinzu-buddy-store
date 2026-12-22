# Make your own pet for Dinzu

A **sprite pack** is a folder of pictures that becomes a pet. You need a drawing program that saves
PNG files, and a text editor such as Notepad. You don't need to write any code.

You can start with **one picture**. Dinzu's own green pet stands in for every mood you haven't drawn.

## Quick start

1. In Dinzu, open **Settings → Pets → Sprite packs** and press **Open my packs folder**.
2. Make a new folder there. Its name is up to you, for example `my_cat`.
3. Inside it, make a folder called `happy` and put your picture in it, for example `1.png`.
   Use a see-through (transparent) background. 128 × 128 pixels is a good size.
4. Next to the `happy` folder, make a text file called `pack.yaml` with these lines:

   ```yaml
   name: My Cat
   author: Alex
   credits: Drawn by Alex
   frame_size: 128
   fps: 8
   ```

5. Back in Settings, press **Look again**. Your pet appears. Click it, then press **Save**.

If something is wrong, that page tells you what, for example *"happy: 1.png is 200x200, not 128x128"*.

> In Notepad, choose **Save as type: All files**, or you may get `pack.yaml.txt` by mistake.

## What a pack looks like

```
my_cat/
    pack.yaml
    happy/
        frame_00.png
        frame_01.png
        frame_02.png
    typing/
        frame_00.png
        frame_01.png
    sleeping/
        frame_00.png
```

- There is one folder for each mood, and the folder has the mood's name.
- Pictures play in number order and then start again. `frame_2.png` comes before `frame_10.png`.
- One picture in a folder is fine: the pet stands still in that mood.
- Dinzu leaves out folders that start with `_` or `.`, so you can keep your drafts in `_drafts`.

## pack.yaml

These five lines are needed:

| Line | What it is |
|---|---|
| `name` | The pet's name, up to 24 letters. |
| `author` | Who made the pack. |
| `credits` | Who drew the pictures, where they came from, and the licence if there is one. |
| `frame_size` | The size of **every** picture in pixels: `128`, or `128x96` for width x height. From 16 to 512. |
| `fps` | Pictures per second, from 1 to 20. 8 looks smooth, 4 suits pixel art. |

These are optional:

| Line | What it does |
|---|---|
| `pixel_art: true` | Keeps the pixels sharp when a small picture is made bigger. |
| `same_as` | Lets a mood reuse another mood's pictures (see below). |
| `wear` | Says where hats and outfits go (see below). Without it, your pet wears none. |
| `license` | The licence people may use the pictures under, for example `CC BY 4.0`. Needed for the Store. |
| `description` | One short line about your pet, shown in the Store. |

### Reuse pictures with same_as

```yaml
same_as:
  dizzy: worried        # when dizzy, show the worried pictures
  party: cheering
```

The mood on the right needs its own folder.

### Let your pet wear outfits

Pets earn a flower, a scarf, a crown and more as they level up. On festivals such as Diwali and Holi
they dress up by themselves. To let your pet do that, say where its head and body are:

```yaml
wear:
  top: 0.31                     # the top of the head
  eyes: 0.55                    # the middle of the eyes
  body: [0.2, 0.33, 0.6, 0.6]   # left, top, width, height of the body
  face: 0.8                     # optional: how big the face is (1 = like Dinzu's)
```

The numbers are parts of the picture: `0` is the left or top edge, `0.5` is the middle, `1` is the
right or bottom edge. If the top of the head is at pixel 40 of 128, write `40 / 128 = 0.31`.

Outfits stay in one place while your pictures play, so keep the head in about the same spot. This works
best with square pictures.

## The 24 moods

Draw `happy` first, because your pet shows it most. `typing`, `sleepy`, `sleeping` and `cheering` are good next ones.

| Folder | When it shows |
|---|---|
| `happy` | Everyday use: browsing, chatting, anything else |
| `typing` | Coding or writing documents |
| `cheering` | 45 minutes of focus, or the focus timer ends |
| `stretching` | 50 minutes without a break |
| `waving` | The first hello of the day, or a summary is ready |
| `worried` | An hour in a row of videos or social media |
| `sleepy` | No mouse or keyboard for 5 minutes |
| `sleeping` | Away for 15 minutes |
| `dizzy` | 10 or more app switches in 5 minutes |
| `proud` | Today's focus goal is reached |
| `focus` | The focus timer is running |
| `thinking` | A summary is being written |
| `music` | A music app is in use |
| `meeting` | A Zoom, Teams or Meet call |
| `gaming` | A game is running |
| `reading` | Learning sites |
| `welcome` | Back after 30 minutes or more away |
| `nervous` | An app's time limit is nearly used up |
| `pouty` | An app went over its limit |
| `night` | Still busy after 11 PM |
| `hungry` | 1 to 2 PM with no break for 90 minutes |
| `party` | The weekly focus goal is reached |
| `peekaboo` | Tracking is paused, so the pet covers its eyes |
| `weekend` | Saturdays and Sundays |

## Tips

- Leave a little empty space around your pet, so a jump or a hat isn't cut off.
- Put the feet near the bottom edge. The pet stands on the bottom of the picture.
- Make the last picture lead back to the first, so the movement doesn't jump.
- Use up to 60 pictures per mood. 4 to 16 is usually enough.
- The pet is usually 72 to 140 pixels tall on screen, so tiny details get lost.
- Changed a picture? Press **Look again**, and the pet on your desktop shows it too.

## Share a pack

Zip the folder and send it. The other person unzips it into their packs folder, so that `pack.yaml` is
directly inside the pack's folder: `packs/my_cat/pack.yaml`.

Only share pictures you drew yourself or are allowed to share, and name the artist in `credits`. A pack
has only pictures and a text file. Dinzu never runs anything from it.

**Put it in the Store** so anyone can install it in one click, and add a summary style if you like:
see [SUBMITTING.md](SUBMITTING.md).

## When something is wrong

| Settings says | What to do |
|---|---|
| there's no pack.yaml in the folder | Check the name. It may be `pack.yaml.txt`, or there may be a folder inside the folder. |
| pack.yaml has a typing mistake near line 3 | Look for a missing `:` or space after it. Put text that contains `:` inside quotes. |
| pack.yaml is missing: fps | Add that line. |
| happy: 1.png is 200x200, not 128x128 | Make every picture the same size as `frame_size`. |
| happy: 1.png isn't a PNG picture I can read | Save it again as PNG. Renaming a `.jpg` file isn't enough. |
| cat: not a mood I know | The folder name must be one of the 24 moods above. |

A mistake in one mood only affects that mood. Dinzu stands in for it, and the rest of the pack works.

## Look at an example

Three packs come with Dinzu: **Chai**, **Scribble** and **Pixel Pup**. In the source code they are in
`assets/packs/`. Pixel Pup is the simplest one: 12 folders of tiny 32 × 32 pictures.

When you run Dinzu from the source code, your own packs go in `assets/packs/` too. With the installed app they
go in the folder that **Open my packs folder** shows. If your pack has the same folder name as one of
Dinzu's, yours is used.
