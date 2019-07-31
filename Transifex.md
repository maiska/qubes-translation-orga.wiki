### Transifex

[Already uploaded files for translation](https://github.com/QubesOS/qubes-issues/issues/1452#issuecomment-283167774)

vm manager (os), intro, user faq, glossary and getting started

### Transifex specifics

- Transifex included support for [markdown](https://docs.transifex.com/formats/markdown) 
    + including GFM
    + Transifex treats each line in a list as a single string and hides list markers in the Editor
    + Each item in a GFM task list will also be treated as a single string, with the checkbox elements 
    + Transifex will treat each code block as a single string
    + HTML tables will be treated as a single string 
    + Transifex treats each cell in a GFM table as a standalone string
    + Transifex support for [HTML](https://docs.transifex.com/translation/html-files)
       	+ **TODO**
    + each sentence on a separate line [tool](https://github.com/gsganden/sentence_separator)

#### Tasks
- assign categories to resources for easy mapping in the repo dir?

#### Workflow
1. you can add an additional step after translation beyond Review: Proofread (under settings/workflow)
2. Translation Checks could be useful according to [documentation](https://docs.transifex.com/setup/setting-translation-checks#section-custom-variables): you can define custom placeholders tied to a file format. The problem is I do not see any left sided menu in Transifex **TODO**

### Problems

1. Dealing with html files as described [in](https://github.com/QubesOS/qubes-issues/issues/3548#issuecomment-363554990). Partial solution: see [[Workflow]] point 2 above
2. Dealing with yaml as described [in](https://github.com/QubesOS/qubes-issues/issues/3548#issuecomment-375058348)
3. Renaming files before uploading, [see](https://github.com/QubesOS/qubes-issues/issues/3548#issuecomment-375884736) -> perhaps do not rename, but assign a predefined [category](https://docs.transifex.com/projects/categorizing-and-prioritizing-resources/), should be viewable/traversable also via [api](https://docs.transifex.com/api/resources).

