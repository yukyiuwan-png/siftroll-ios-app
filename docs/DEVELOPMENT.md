# SiftRoll development notes

Internal workflow and troubleshooting notes, moved out of the README so the README can stay focused on the product.

## Repository (GitHub as primary)

Use GitHub as the source of truth for clones, CI, and day-to-day pushes. Cursor's Origin remote (`yuk-yiu-wan/siftroll` on cursor.com/codebase) can stay as a mirror after you sync from GitHub.

### One-time setup

1. Connect GitHub in Cursor: Cursor Dashboard, Integrations, connect your GitHub account.
2. GitHub repo: `yukyiuwan-png/siftroll-ios-app` (public, `main`).
3. Push the latest `main` from your Mac (Cloud Agents push to Cursor Origin only; GitHub needs your credentials):

   ```bash
   cd ~/siftroll
   bash Scripts/push-to-github.sh
   ```

   Or manually:

   ```bash
   git remote add github https://github.com/yukyiuwan-png/siftroll-ios-app.git  # once
   git pull origin main
   git push github main
   ```

   If you committed in Xcode first, run `git push origin main` before `git push github main` so both remotes match. Script path: `Scripts/push-to-github.sh` (folder name is `Scripts`, not `Script`).

   If `git pull origin main` aborts because Xcode changed `project.pbxproj` or left an untracked `project.xcworkspace/contents.xcworkspacedata`, stash everything, pull, then push:

   ```bash
   cd ~/siftroll
   git stash push -u -m "Mac Xcode before origin sync"
   git pull origin main
   bash Scripts/push-to-github.sh
   ```

   Your stashed copy stays in `git stash list` if you need to compare. Prefer the remote `project.pbxproj` on `main` (duplicate Compile Sources fix); only `git stash pop` if you know you need a local-only change.

4. Point Cursor Codebase at GitHub: cursor.com/codebase, Sync from GitHub, choose `siftroll`. After this, treat GitHub as canonical; pull agents' work from GitHub when you work locally.

### Daily workflow (GitHub primary)

```bash
git pull github main
# edit in Xcode
git add -A && git commit -m "Describe your change"
git push github main
```

If you still have a Cursor `origin` remote and want both updated:

```bash
git push github main && git push origin main
```

Clone (GitHub):

```bash
git clone https://github.com/yukyiuwan-png/siftroll-ios-app.git
cd siftroll-ios-app
open SiftRoll.xcodeproj
```

## Open the Xcode project (important: repo root)

After clone, the layout must look like this: `SiftRoll.xcodeproj` and the `SiftRoll/` source folder are siblings at the repository root.

```text
siftroll/                    repository root (cd here)
  SiftRoll.xcodeproj         open THIS
  SiftRoll/                  source folder
```

From Terminal, work from the repo root after clone. In Finder, open the repo folder and double-click `Open SiftRoll in Xcode.command` (or double-click `SiftRoll.xcodeproj`).

If you see "The file .../SiftRoll/SiftRoll.xcodeproj does not exist", you are in a subfolder, not the repo root. Run `pwd` and `ls`; go up with `cd ..` until `ls` shows `SiftRoll.xcodeproj` next to `SiftRoll/`.

## Troubleshooting

### Fix modified: SiftRoll/siftroll (modified content) / empty commit

That means a second git repo was cloned inside the project (e.g. `SiftRoll/siftroll` or `siftroll-1`). The outer repo cannot commit those files; they also cause duplicate Swift compile errors.

```bash
cd ~/siftroll
git pull github main
rm -rf SiftRoll/siftroll siftroll-1  # delete nested clones
```

Never run `git clone ... siftroll` into `SiftRoll/`. Keep one repo root with `SiftRoll.xcodeproj` beside the `SiftRoll/` source folder.

### Fix "Invalid redeclaration" / "ambiguous for type lookup"

These errors mean Xcode is compiling the same Swift file twice (common after a nested clone or an old synchronized-folder project).

```bash
cd ~/siftroll
git pull github main  # or origin main
git checkout github/main -- SiftRoll.xcodeproj  # reset project file
```

In Xcode: target SiftRoll, Build Phases, Compile Sources: each `.swift` file should appear once. Remove any duplicate rows or a second `SiftRoll` folder reference. Then Product, Clean Build Folder (Shift-Command-K) and build again.
