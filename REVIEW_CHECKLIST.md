# Store review checklist (for Dinzu's maker)

Go through this for every new pack and every update, before running `tools\store.py add`.
If something isn't a clear **yes**, ask the author in the pull request, or say no.

## 1. Let the tool check it

```
.venv\Scripts\python.exe tools\store.py check ..\dinzu-buddy-store\submissions\<folder>
```

- [ ] It says **Problems: none**. The tool runs the same checks Dinzu runs on install: only
      `pack.yaml`, `style.yaml`, `bubble.yaml`, `sayings.yaml`, `preview.png` and `<mood>/<name>.png`;
      every PNG a real PNG; the pack readable; the style, bubble and sayings allowed; one kind per
      pack; no links or zip bombs; under 25 MB.
- [ ] No warnings you don't understand.

## 2. Look at every picture yourself

Open each mood folder (or the preview sheet in the PR) and look at **all** the frames, not only the
first one. A bad picture can be hidden in the middle of a mood.

- [ ] **Safe for everyone:** nothing violent, scary, sexual, hateful, political, or about drugs or
      alcohol. No rude gestures or words, in any language, even small ones in a corner.
- [ ] **No copyrighted characters:** it doesn't look like a character from a film, game, cartoon,
      anime, comic or brand (or a mascot), even renamed or recoloured. When it's close, say no.
- [ ] **No logos, brands or trademarks** anywhere in the pictures, including on props.
- [ ] **No real people:** no photos, no faces of real people.
- [ ] **No text or links hidden in the pictures:** no web addresses, QR codes, phone numbers,
      usernames or "visit…" messages.
- [ ] The preview shows the same pet as the pack (not something else to get clicks).

## 3. Read the words

- [ ] `name` and `description` are friendly and true, with no other app's or company's name.
- [ ] **Credits** say who made the pictures, and match the PR author (or the PR explains who helped).
- [ ] **License** is one that allows sharing (CC BY 4.0, CC0, or similar). No "all rights reserved",
      no "non-commercial only" unless you're sure that's fine.
- [ ] **Style instructions** (the tool prints them): tone and wording only. Say no to anything that
      asks the AI to change facts, invent things, add links, ask for personal details, mention
      products, be mean, or "ignore" Dinzu's rules.
- [ ] **Sayings** (the tool prints every line, by moment): read them all. Kind, safe for everyone, in
      any language; no real people, products or brands; nothing that pressures, guilts or mocks; and
      true to the moment (a stretch line suggests a stretch, a night line suggests rest). A line must
      never pretend Dinzu is watching, recording or sending anything.
- [ ] **Bubble style**: the preview shows this bubble, the words are easy to read (the tool already
      checks the contrast), and the sticker is a friendly emoji or symbol, not a word or a logo.

## 4. Who sent it

- [ ] The author says they made it (or have permission).
- [ ] If it's an update: it's the same author (or they agreed), and the new version number is higher.

## 5. Add, sign and publish

```
.venv\Scripts\python.exe tools\store.py add ..\dinzu-buddy-store\submissions\<folder> --id <id> --version 1.0.0
cd ..\dinzu-buddy-store
git add -A
git commit -m "Add <name> 1.0.0"
git push
```

- [ ] `<id>` is small letters, numbers and dashes (like `cloud-puff`), and it's never reused for a
      different pack.
- [ ] After pushing, open the Store tab in Dinzu, press Refresh, install it, and use it as your pet.

## Taking a pack down

If a problem is found later: `tools\store.py remove --id <id>`, then commit and push. Nobody new can
install it. People who already have it keep it, so for a serious problem, also say so in the store
repo's README.
