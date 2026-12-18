<p align="center">
  <img src="icon.png" width="128" alt="Tawiko icon">
</p>

# Tawiko

A fast, native Git client for macOS that shows what your coding agent changed.

<p align="center">
  <a href="https://github.com/zeffou/tawiko/releases/latest/download/Tawiko.dmg"><b>⬇ Download Tawiko for Mac</b></a><br>
  <a href="https://tawiko.com/">Website</a> · <a href="https://tawiko.com/pricing">Pricing</a> · <a href="https://tawiko.com/changelog">Changelog</a>
</p>

<p align="center">
  <img src="screenshot.jpg" alt="Tawiko showing the history of a branch with a diff, dark theme">
</p>

## Made for working with coding agents

- **See what your agent changed.** Files show up in the working copy as the agent
  writes them. Read each change, then stage only the lines you want.
- **Catch co-author lines before you push.** Tawiko warns you when a commit
  carries a co-author, a "generated with" line or another author.
- **Undo the last step.** Press ⌘Z to undo a commit, merge, rebase, reset or
  checkout, or restore a snapshot of your uncommitted work.

## Install

1. [Download Tawiko.dmg](https://github.com/zeffou/tawiko/releases/latest/download/Tawiko.dmg)
   and open it.
2. Drag **Tawiko** into your Applications folder.
3. Open Tawiko. macOS asks you to confirm, because the app came from the internet.
4. Open or clone a repository. If it lives in Documents, Desktop or Downloads,
   macOS asks you to let Tawiko read that folder.

Tawiko is signed and notarized by Apple. It looks for new versions once a day,
and you can check yourself with **Tawiko → Check for Updates…**.

## Features

- **Working copy:** stage by file, chunk or line, with unified, side-by-side and image diffs
- **History:** commit graph, search, file history and blame
- **Rewriting:** interactive rebase with a preview, absorb and stacked branches
- **Branches:** drag one onto the current branch to merge, then check the result before committing; worktrees, submodules and Git LFS
- **Conflicts:** resolve them side by side, or in your own merge tool
- **Recovery:** undo repository operations and restore snapshots of uncommitted work
- **Pull requests:** GitHub, GitLab, Bitbucket and Azure DevOps, with build status
- **Accounts:** several GitHub accounts, picked per project or by your Git folder rules, with a warning before a commit goes out under an unexpected name
- **Looks:** light or dark, solid or glass, in your own colours
- **Many repositories:** fetch or pull them all at once
- **Command palette:** reach any action, branch, commit or file with ⌘K

## Price

Every feature is free for 30 days, with no account and no card. After that,
Pro is $40 per person a year. Without Pro you can still open your repositories
and read their history. See [pricing](https://tawiko.com/pricing).

## Requirements

- A Mac with Apple silicon or Intel, running macOS 14 or later
- Git, which comes with the Xcode command line tools (`xcode-select --install`)

## Privacy

The app has no analytics or telemetry. It connects only to your Git remotes, the
services you set up, GitHub to check for updates and, if you enter a licence key,
the licence server. Account tokens are stored in the macOS Keychain. See the
[privacy policy](https://tawiko.com/privacy).

## Support

Choose **Help → Send Feedback…** in the app, or write to info@tawiko.com.

## Who makes it

Tawiko is made by [Tumba Mulamba](https://tumba.pages.dev/), a web developer in Sweden.
This repository holds the releases; the source code is not public.

## License

© 2026 Tumba Mulamba. All rights reserved.
