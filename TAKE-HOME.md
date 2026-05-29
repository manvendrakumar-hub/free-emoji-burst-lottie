# Take-Home: Copy Work Repos to Your Personal GitHub

> Do everything below from your **personal computer at home**, not the work laptop.
> Never sign personal credentials into the office laptop — that's the whole point of this guide.

## Work-account repos to bring home

| Repo                        | URL                                                                 |
|-----------------------------|----------------------------------------------------------------------|
| free-emoji-burst-lottie     | https://github.com/manvendrakumar-hub/free-emoji-burst-lottie       |

*(Add more rows here as new repos are created on the work account.)*

## Personal GitHub username

> _Fill this in when you set up / first log into your personal GitHub at home._

`https://github.com/__________________`

## Quickest path (no CLI needed) — 30 seconds per repo

### Option A: Import (independent copy, no fork link)
1. From personal device, sign into GitHub with your personal account
2. Open https://github.com/new/import
3. Paste source URL (from table above)
4. Pick **your personal account** as owner, choose a repo name, **Public**
5. **Begin import**

### Option B: Fork (keeps a visible link to the original)
1. From personal device, sign into GitHub with your personal account
2. Open the source URL above
3. Click **Fork** (top right)
4. Pick your personal account
5. Done — now at `github.com/<your-personal-username>/<repo>`

**Pick Import** if you don't want the work account showing up in your personal repo's "forked from" header.
**Pick Fork** if you want the convenience of pulling updates from the work repo later.

## After the copy is on your personal account

Clone it to any device with this single command (no auth needed for read; auth needed only when pushing):

```bash
git clone https://github.com/<your-personal-username>/free-emoji-burst-lottie.git
cd free-emoji-burst-lottie
open preview/preview-portable.html   # macOS — double-clicks the preview
```

To work on it:

```bash
pip install -r scripts/requirements.txt
python3 scripts/render_labels.py
python3 scripts/build_lotties.py
```

## Why this is safe at work

- The work-account repo is **public** — anyone can read it. No credentials are exchanged.
- GitHub's **Import** and **Fork** features run server-side on github.com. Your office laptop is not involved.
- You only need to sign into the personal account on a **personal device**.
- Future repos: as long as they're public on the work account, the same flow works.

## If a future repo needs to be private on the work account

Then this flow doesn't work because your personal account won't have read access. Options:
1. Keep it public — the simplest answer.
2. Or, at end of day, ask Lenskart IT/legal whether the project is OK to be public. (Most "free open-source starter kit" type repos are fine.)
3. Or, if the project must stay private and you need a personal copy: export as a `.zip` from GitHub's "Code → Download ZIP" using just the public web UI, take it home on a USB drive, then push it to personal account from home.
