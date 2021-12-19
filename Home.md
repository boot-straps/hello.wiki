Welcome to the hello wiki!

This is the MAIN landing page.

I am [@./home](./home)  
This is also [home](home)  
.md Not rendered in gitlab [md-home]  

There is a file with hierarchy format  
Created with [[wikilink|home.hierarchy]] tag   
Here is the link [hierarchy](home.hierarchy) :smile:  
.md isn't rendered in gitlab [md-hierarchy]  

But vscode standard preview doesn't render hierarchy format :cry: 

### Solution (compromise):

[AGhome](home.hierarchy "Home Hierarchy page")  ==> [🔗](home.hierarchy.md "Home Hierarchy page") [[home.hierarchy]]

Note that the link icon include the .md file extension to make it work for vscode preview.

Gitlab & dendron preview sees it as link icon followed by normal wikilink. Click on the wikilink to navigate and open the file. Gitlab click on the link icon will show raw text. Dendron click on the link icon won't produce anything.

Vscode preview sees it as link icon followed by as static hierarchy inside double square bracket. Click on the link icon to navigate and open the .md file. Vscode click on the hierarchy won't produce anything. 

---
[wikilink|home.hierarchy]: home.hierarchy (🔗[[home.hierarchy]])
[md-home]: home.md
[md-hierarchy]: home.hierarchy.md