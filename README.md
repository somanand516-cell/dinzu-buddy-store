# Dinzu Buddy Store

Pets and summary styles for [Dinzu Buddy](https://github.com/somanand516-cell/dinzu-buddy-releases),
the desk pet for Windows. Open the **Store** tab in Dinzu to browse them and install one in one click.

| Pack | What it is |
|---|---|
| **Cloud Puff** by Dinzu | 🐾 A fluffy cloud pet (24 moods) · ✍️ "Cozy storyteller" summary style |

## Safe by design

- **Data only.** A pack is PNG pictures and two small text files (`pack.yaml`, `style.yaml`).
  Dinzu refuses anything else (programs, scripts, links, odd folders) before it installs.
- **Checked by a person.** Every picture and every word is looked at before a pack is listed
  ([the checklist](REVIEW_CHECKLIST.md)).
- **Signed.** `index.json` is signed by Dinzu's maker. Dinzu only uses a list with a valid signature,
  and checks each download against the SHA-256 in that list.
- **Nothing about you is sent.** Opening the Store downloads public files from this repo, and that's all.

## Send in your own pet

Read [SUBMITTING.md](SUBMITTING.md), put your folder in `submissions/`, and open a pull request.

## What's in here

```
index.json        the signed list Dinzu reads
packs/            the packs, zipped (<id>-<version>.zip)
previews/         the pictures shown in the Store
submissions/      the packs as folders, as they were sent in
```

The pictures belong to their authors. Each pack's license and credits are in its `pack.yaml`
and in the Store.
