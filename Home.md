Hello World

This is the MAIN landing page.

### Links Compatibility (compromise):

| Path | vscode | gitlab & github | dendron
| ---  | ---    | ---             | ---
| home | [home](home.md) | [home](home) | [[home]] 
| hierarchy.home | [hierarchy.home](hierarchy.home.md) | [hierarchy.home](hierarchy.home) | [[hierarchy\|hierarchy.home]]

Note: vscode standard preview doesn't support wikilinks and md files without extension. Gitlab & Github will show md files with extension without rendering (raw)

The link icon refer to the .md file extension to make it work for vscode preview. Wikilink separator must be excaped inside a table (might not work).
Unfortunately wikilink relative path doesn't work inside vault in gitlab & github. Workaround by using ref-style reference for the inside bracket of the wikilink. 

### Solution for all vscode+gitlab+github+dendron:

[hierarchy|hierarchy.home]: <hierarchy.home>
[≫hierarchy]: <hierarchy.home.md>
[🔗][≫hierarchy] [[hierarchy|hierarchy.home]]
