# Dinzu Buddy Store

Pets, summary styles, speech bubbles and sayings for [Dinzu Buddy](https://github.com/somanand516-cell/dinzu-buddy-releases),
the desk pet for Windows. Open the **Store** tab in Dinzu to browse them and install one in one click.

| Pack | What it is |
|---|---|
| **Cloud Puff** by Dinzu | 🐾 A fluffy cloud pet (24 moods) · ✍️ "Cozy storyteller" summary style |
| **Candy stripe** by the Dinzu Buddy team | 💬 A pink, sweet speech bubble with a candy on top |
| **Night sky** by the Dinzu Buddy team | 💬 A dark blue speech bubble with little stars |
| **Pirate talk** by the Dinzu Buddy team | 🗨️ Your pet talks like a friendly pirate. Arr! |
| **Calm and kind** by the Dinzu Buddy team | 🗨️ Gentle, mindful words |

Bubble styles and sayings need Dinzu Buddy 3.0 or newer (older versions don't list them).

## Safe by design

- **Data only.** A pack is PNG pictures and small text files (`pack.yaml`, `style.yaml`,
  `bubble.yaml`, `sayings.yaml`).
  Dinzu refuses anything else (programs, scripts, links, odd folders) before it installs.
- **Checked by a person.** Every picture and every word is looked at before a pack is listed
  ([the checklist](REVIEW_CHECKLIST.md)).
- **Signed.** `index.json` is signed by Dinzu's maker. Dinzu only uses a list with a valid signature,
  and checks each download against the SHA-256 in that list.
- **Nothing about you is sent.** Opening the Store downloads public files from this repo, and that's all.

## Send in your own pet, bubble or sayings

Read [SUBMITTING.md](SUBMITTING.md), put your folder in `submissions/`, and open a pull request.

## What's in here

```
index.json        the signed list Dinzu reads
packs/            the packs, zipped (<id>-<version>.zip)
previews/         the pictures shown in the Store
submissions/      the packs as folders, as they were sent in
```

The pictures belong to their authors. Each pack's license and credits are in its `pack.yaml`
(or `bubble.yaml` / `sayings.yaml`) and in the Store.
