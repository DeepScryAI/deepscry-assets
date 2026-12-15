# Google Drive (`rclone` + `git-annex`) Setup Guide

This guide covers configuring `rclone` and `git-annex` to fetch (and optionally
push) large binary data objects backed by DeepScry's Google Drive store
(`deepscry_store`).

It is kept identical across `DeepScryAI/deepscry-decks`,
`DeepScryAI/deepscry-selfplay`, and `DeepScryAI/deepscry-assets`.

---

## 1. Google Drive Folder Structure (`deepscry_store`)

All DeepScry `git-annex` object stores live under a single top-level Google
Drive folder named **`deepscry_store`** (referenced by `root_folder_id` in
`rclone.conf`). Each repository uses its own dedicated subfolder so object
hashes are never mixed and access can be granted and audited cleanly:

| Drive path (under `deepscry_store`) | Repository | Special remote | Status |
| --- | --- | --- | --- |
| `annex/decks/` | [`DeepScryAI/deepscry-decks`](https://github.com/DeepScryAI/deepscry-decks) | `gdrive` (`target=gdrive_rrn`, `prefix=annex/decks`, `rclone_layout=lower`, `encryption=none`) | Active (~189.4 MiB / 329 objects) |
| `annex/deepscry-selfplay/annex-objects/` | [`DeepScryAI/deepscry-selfplay`](https://github.com/DeepScryAI/deepscry-selfplay) | `gdrive` (`target=gdrive_rrn`, `prefix=annex/deepscry-selfplay/annex-objects`, `rclone_layout=lower`, `encryption=none`) | Active (~110.1 MiB total under `annex/deepscry-selfplay/`) |
| `annex/images/` | [`DeepScryAI/deepscry-assets`](https://github.com/DeepScryAI/deepscry-assets) / future image stores | Reserved 3rd object store (`annex/images/.keep` placeholder created) | Reserved (current `deepscry-assets` design masters live directly in Git) |

> **Note:** `annex/deepscry-selfplay/` also contains farm-shipping staging
> directories (`x86-64-v3/`, `.receipts/`) alongside `annex-objects/`, and
> `backups/` sits beside `annex/` at the root of `deepscry_store`. Do not mix
> manual files into `annex/decks/`, `annex/deepscry-selfplay/annex-objects/`,
> or `annex/images/`.

---

## 2. Prerequisites

Install `git`, `git-annex`, `rclone`, and the
[`git-annex-remote-rclone`](https://github.com/git-annex-remote-rclone/git-annex-remote-rclone)
adapter (v0.8) on your `PATH`.

### Ubuntu / Debian / WSL

```sh
sudo apt-get update
sudo apt-get install -y git git-annex rclone curl

mkdir -p ~/.local/bin
curl -fsSL \
  https://raw.githubusercontent.com/git-annex-remote-rclone/git-annex-remote-rclone/v0.8/git-annex-remote-rclone \
  -o ~/.local/bin/git-annex-remote-rclone
chmod +x ~/.local/bin/git-annex-remote-rclone
```

Make sure `~/.local/bin` is on your `PATH`, then verify:

```sh
which git-annex rclone git-annex-remote-rclone
git-annex version | head -n 1
rclone version | head -n 1
```

---

## 3. Setup (Recommended for Everyone — Collaborators, Bots, and Dev Hosts)

Everyone uses **their own Google account and OAuth login** pinned to the shared
`deepscry_store` folder via a Drive shortcut + `root_folder_id`. No OAuth
tokens or `rclone.conf` files are ever shared between people.

### Step 1: Receive the Google Drive share

Ask Ryan to share the parent **`deepscry_store`** Google Drive folder with your
Google account:
- **Viewer** access for read-only fetching (`git annex get`), or
- **Editor** access if you will also upload new annex objects (`git annex copy --to gdrive`).

### Step 2: Add a Drive shortcut and copy the folder ID

1. Open the shared **`deepscry_store`** folder in Google Drive (under **Shared
   with me**).
2. Right-click `deepscry_store` → **Organize** → **Add shortcut** → add it to
   **My Drive**.
3. Open the folder in your browser and copy its folder ID from the URL:
   ```text
   https://drive.google.com/drive/folders/<deepscry_store_folder_id>
   ```

### Step 3: Create your `gdrive_rrn` remote with `rclone config`

> **Important — remote name:** Name your rclone remote **`gdrive_rrn`**.
> The shared `git-annex` metadata in `deepscry-decks` and `deepscry-selfplay`
> records `target=gdrive_rrn`, so `git annex enableremote gdrive` automatically
> binds to the rclone remote named `gdrive_rrn` without extra flags.

Run `rclone config` and authenticate with your own Google account:

```sh
rclone config
```

Recommended answers during `rclone config`:
- `n` (New remote)
- `name>` **`gdrive_rrn`**
- `Storage>` **`drive`** (Google Drive)
- `client_id>` *(leave blank for default, or use your own Google Cloud OAuth client)*
- `client_secret>` *(leave blank if `client_id` is blank)*
- `scope>` **`1`** (`drive` — full access to files your account can see, or **`2`** `drive.readonly` if you only need read access).
  *(Use `drive` or `drive.readonly` rather than `drive.file`[^drive-file] so rclone can see files uploaded by other accounts inside the shared `deepscry_store` folder.)*
- `service_account_file>` *(leave blank unless using a GCP service account)*
- `Edit advanced config?>` **`y`**
- `root_folder_id>` **`<deepscry_store_folder_id>`** *(paste the ID from Step 2)*
- Accept defaults for the remaining advanced prompts.
- `Use web browser to automatically authenticate rclone with remote?>`
  - **`y`** on a machine with a browser, OR
  - **`n`** on a headless server/bot host, then run `rclone authorize "drive"` on a machine with a browser and paste the resulting token into the prompt.
- `Configure this as a Shared Drive (Team Drive)?>` **`n`**
- `y` to save, `q` to quit.

Lock down permissions and verify that your remote sees the three object stores
under `annex/`:

```sh
chmod 600 ~/.config/rclone/rclone.conf
rclone lsd gdrive_rrn:
rclone lsd gdrive_rrn:annex
```

Expected output under `gdrive_rrn:annex`:
```text
          -1 ...        -1 decks
          -1 ...        -1 deepscry-selfplay
          -1 ...        -1 images
```

### Step 4: Clone `dev-deepscry` (or individual repos) and enable `git-annex`

#### Option A — Via `dev-deepscry` submodules (recommended)

```sh
git clone https://github.com/rrnewton/dev-deepscry.git
cd dev-deepscry
git submodule update --init deepscry-decks deepscry-selfplay deepscry-assets
```

Plain submodule checkout downloads **zero** `git-annex` binary objects — only
lightweight Git trees and symlinks.

#### Option B — Clone an individual data repository directly

```sh
git clone https://github.com/DeepScryAI/deepscry-decks.git
git clone https://github.com/DeepScryAI/deepscry-selfplay.git
git clone https://github.com/DeepScryAI/deepscry-assets.git
```

#### Initialize `git-annex` and enable `gdrive`

Run these three commands inside `deepscry-decks` and/or `deepscry-selfplay`:

```sh
cd deepscry-decks          # or cd deepscry-selfplay
git annex init "$(hostname -s)"
git annex enableremote gdrive
git annex info gdrive
```

`git annex info gdrive` should report `remote: gdrive` as enabled and show the
`rclone` external special remote pointing at `target=gdrive_rrn`.

### Step 5: Verify end-to-end and partially materialize data (`get` / `drop`)

Download only the files or subtrees you actually need, and drop them when you
want to reclaim local disk space:

```sh
# In deepscry-decks (~375 KB verification fetch):
git annex get -- shards/paupergeddon/format-pauper/0001-00002.dsshard
ls -lh shards/paupergeddon/format-pauper/0001-00002.dsshard
# Fetch a whole source or source+format when needed:
git annex get -- shards/paupergeddon
git annex get -- shards/magic-gg/format-modern
# Reclaim local disk space (remote still holds the copy):
git annex drop -- shards/paupergeddon

# In deepscry-selfplay (fetch one small file from index.jsonl):
git annex get -- buckets/legacy-farm/x86-64-v3/run_2671000000/00000/sub_00000586/policy.jsonl.zst
ls -lh buckets/legacy-farm/x86-64-v3/run_2671000000/00000/sub_00000586/policy.jsonl.zst
# Reclaim local disk space:
git annex drop -- buckets/legacy-farm/x86-64-v3/run_2671000000/00000/sub_00000586/policy.jsonl.zst
```

---

## 4. Troubleshooting

- **`git-annex-remote-rclone` not found:** Ensure `~/.local/bin/git-annex-remote-rclone`
  exists, is executable (`chmod +x`), and `~/.local/bin` is in `PATH`.
- **`rclone` says remote `gdrive_rrn` not found:** Check `rclone listremotes`.
  The remote must be named `gdrive_rrn:` to match `target=gdrive_rrn` in the
  shared `git-annex` remote configuration.
- **`rclone lsd gdrive_rrn:annex` is empty:** Confirm that (1) `deepscry_store`
  is shared with your Google account, (2) `root_folder_id` in
  `~/.config/rclone/rclone.conf` is the folder ID of `deepscry_store`, and (3)
  your OAuth scope is `drive` (or `drive.readonly`), not `drive.file`.
- **Never commit credentials:** Keep `~/.config/rclone/rclone.conf` mode `600`
  and never paste OAuth tokens or `client_secret` into Git, logs, or chat.

---

[^drive-file]: **Note for internal DeepScry agents:** A limited set of original
    developer machines (WinGamingPC, Fedora dev container, `cx23.deepscry.net`)
    also use a `drive.file`-scoped `[gdrive_rrn]` stanza pinned to the same
    `root_folder_id`. That works only for the original Google account that owns
    the Drive objects; all new machines, collaborators, and external bots should
    use the Drive-shortcut + `root_folder_id` setup in Section 3 above.
