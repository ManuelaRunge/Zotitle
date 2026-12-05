Zotitle
=================

[![Zotero Plugins grade](https://zoteroplugins.org/badge/zotitle.svg)](https://zoteroplugins.org/p/zotitle)
[![Latest release](https://img.shields.io/github/v/release/ManuelaRunge/Zotitle?label=latest%20release)](https://github.com/ManuelaRunge/Zotitle/releases/latest)

Simple Zotero plugin to change the titles of selected Zotero items into `UPPERCASE`, `lowercase`, `Sentence case`, `Title Case`, or `Headline-style capitalization`.

**Edit multiple titles**

Select the items in Zotero, right-click the selection, and choose a style under **Change title case**.

| Lowercase | Headline style |
| --- | --- |
| [<img src="docs/zotitle-lowercase.png" width="280" alt="Six selected titles in lowercase">](docs/zotitle-lowercase.png) | [<img src="docs/zotitle-headline-style.png" width="280" alt="The same six titles in headline style">](docs/zotitle-headline-style.png) |

If you find any issues or have any comments or suggestions, please let me know by creating an issue.

### Forthcoming updates 
- add preferences to:
   - allow user-defined exceptions to upper and lower case changes
   - enable to keep country names capitalized per default
   - allow user-defined minor words for headline-style capitalization
- add new functionality to italicize user-defined scientific terms


### Change log and credits   

**2026**  
- September 2026: v1.1.2 improved headline-style capitalization for `from`, `with`, subtitle words after colons, and abbreviations using Codex.
   -  `Headline-style capitalization` keeps common minor words lowercase unless they are the first word, last word, or the first word after a colon. Minor words currently include articles (`a`, `an`, `the`), coordinating conjunctions (`and`, `but`, `or`, `nor`, `for`, `so`, `yet`), and short prepositions (`as`, `at`, `by`, `for`, `from`, `in`, `of`, `on`, `per`, `to`, `up`, `via`, `with`).
   -  Abbreviations such as `WHO`, `WHO's`, `R&D`, `HIV`, and `COVID-19` are preserved.
   - v1.1.1 removed legacy Zotero 6 RDF/XUL plugin code.
   - v1.1.1 added headline-style capitalization with lowercase minor words.
   - v1.1.0 updated plugin metadata and menu registration for Zotero 10 compatibility.
  
**2023**  
- August 2023: initial release for basic functionality
- August 2023: found this awesome zotero-plugin [eschnett/zotero-citationcounts](https://github.com/eschnett/zotero-citationcounts/tree/master), that I used as a template and learning guide.  
- July 2023: found [dcartertod/zotero-plugins](https://github.com/dcartertod/zotero-plugins/tree/main) and borrowed temporarily `make-xpi.ps1`.
  
**2022**  
- later in 2022: tried using [hello-world](https://github.com/zotero/zotero-hello-world) (not working for me) and [Zotfile](https://github.com/jlegewie/zotfile) (amazing plugin but too complex for me).  
- January 2022: created intial plugin folder structure using the  [zotero plugin generator](https://www.npmjs.com/package/generator-zotero-plugin),   
