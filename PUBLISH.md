# How to publish this

Everything in this folder is ready. These are the steps left, all done on GitHub itself or by you in a terminal.

## 1. Create the repository

On github.com: **New repository** → name it `expofile-releases` → owner `0DAYOTA` → **Public** → do not add a README, license, or `.gitignore` there, this folder already has them.

## 2. Push this folder

```powershell
cd D:\projects\plugins\expofile-releases
git init
git add .
git commit -m "Expofile releases: README, license, changelog"
git branch -M main
git remote add origin https://github.com/0DAYOTA/expofile-releases.git
git push -u origin main
```

## 3. Publish the first release

On github.com, open the repository, click **Releases** → **Create a new release**.

| Field | Value |
|---|---|
| Tag | `v1.28.0` |
| Release title | `Expofile 1.28.0` |
| Description | Paste the `1.28.0` section from [CHANGELOG.md](CHANGELOG.md) |
| Attach files | All three files in `to-upload/`: the `.exe`, the `.blockmap`, and `latest.yml` |

Click **Publish release**.

## 4. Check it worked

- Visit `github.com/0DAYOTA/expofile-releases/releases/latest`, the three files should be there.
- An installed Expofile (1.27.0 or older) should, next time it's open, find this release and offer the update.

## Every future version

1. Build it (`npm run dist` in the `expofile` project).
2. Update `CHANGELOG.md` here with the new entry (copy from `src/renderer/news.js`).
3. Put the three new files in `to-upload/` (they're not committed, `.gitignore` skips that folder).
4. Publish a new GitHub release with the new tag and those three files.

## What never goes here

No file from `expofile/src`. This repository is downloads only.
