---
id: BcAHxufy1ZqGjyt14qKP3
title: Home
desc: ''
updated: 1639921967619
created: 1639917790476
---

Hello Dendron World!

This is the MAIN landing page.

### Links Compatibility (compromise):

| Path | vscode | gitlab & github | dendron
| ---  | ---    | ---             | ---
| root (use /) | [root](/home.md) `[root](/home.md)√` | [root](home) `[root](home)`<br>[root](/home) `[root](/home)√` | [[root\|home]] `[[root\|home]]`<br>[[root\|/home]] `[[root\|/home]]√`<br>[[root\|./home]] `[[root\|./home]]`
| home (use ./) | [home](home.md) `[home](home.md)`<br>[home](./home.md) `[home](./home.md)√` | [home](./home) `[home](./home)√` | [[home\|/microspacesapp/home]] `[[home\|/microspacesapp/home]]`<br>[[home\|./home]] `[[home\|./home]]√` 
| hierarchy.home (use ./) | [hierarchy.home.md](hierarchy.home.md) `[hierarchy.home.md](hierarchy.home.md)`<br>[./hierarchy.home.md](./hierarchy.home.md) `[./hierarchy.home.md](./hierarchy.home.md)√` | [hierarchy.home](hierarchy.home) `[hierarchy.home](hierarchy.home)`<br>[./hierarchy.home](./hierarchy.home) `[./hierarchy.home](./hierarchy.home)√` | [[/microspacesapp/hierarchy.home]] `×[[/microspacesapp/hierarchy.home]]`<br>[[hierarchy.home]] `×[[hierarchy.home]]`<br>[[./hierarchy.home]] `×[[./hierarchy.home]]√`
| hierarchy (use ./) | [hierarchy](./hierarchy.home.md) `[hierarchy](./hierarchy.home.md)√` | [hierarchy](./hierarchy.home) `[hierarchy](./hierarchy.home)√` | [[hierarchy\|./hierarchy.home]] `×[[hierarchy\|./hierarchy.home]]√`

Note: 
- There isn't relative path support for wikilinks in github & gitlab. Path will always based on the repo (wiki) root.
- vscode standard preview doesn't support wikilinks and dendron notes reference without extension. 
- Gitlab & Github will not render (raw) dendron notes with full extension.

The link icon refer to the .md file extension to make it work for vscode preview. Wikilink separator must be excaped inside a table (might not work).
Unfortunately wikilink relative path doesn't work inside vault in gitlab & github. Workaround by using ref-style reference for the inside bracket of the wikilink. 

### Solution for all vscode+gitlab+github+dendron:

[root|/home]: /home
[home|./home]: ./home
[./hierarchy.home]: ./hierarchy.home
[hierarchy.home]: ./hierarchy.home

[hierarchy|./hierarchy.home]: ./hierarchy.home
[≫hierarchy]: ./hierarchy.home.md
[🔗][≫hierarchy] [[hierarchy|./hierarchy.home]]

[p-hierarchy|/hierarchy.home]: /hierarchy.home
[≫p-hierarchy]: /hierarchy.home.md
[🔗][≫p-hierarchy] [[p-hierarchy|/hierarchy.home]]

