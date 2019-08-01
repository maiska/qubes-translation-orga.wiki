### Transifex

[Already uploaded files for translation]

vm manager (os), intro, user faq, glossary and getting started

### Transifex specifics

- Transifex included support for [markdown] 
    + including GFM
    + Transifex treats each line in a list as a single string and hides list markers in the Editor
    + Each item in a GFM task list will also be treated as a single string, with the checkbox elements 
    + Transifex will treat each code block as a single string
    + HTML tables will be treated as a single string 
    + Transifex treats each cell in a GFM table as a standalone string
    + Transifex support for [HTML]
    + each sentence on a separate line [tool]

#### Tasks

- assign categories to resources for easy mapping in the repo dir?
- force unified translation [of framed links on the side/bottom bar] across all content

#### Workflow

1. you can add an additional step after translation beyond Review: Proofread (under settings/workflow)
2. Translation Checks could be useful according to [documentation]: you can define custom placeholders tied to a file format. The problem is I do not see any left sided menu in Transifex **TODO**

### Problems

1. Dealing with html files as described [comment 06-02-2018]. Partial solution: see [[Workflow]] point 2 above
2. Dealing with yaml as described [comment 21-03-2018]
3. Renaming files before uploading, [comment 24-03-2018] -> perhaps do not rename, but assign a predefined [category], should be viewable/traversable also via [api].

[api]:https://docs.transifex.com/api/resources
[category]:https://docs.transifex.com/projects/categorizing-and-prioritizing-resources/
[comment 24-03-2018]:https://github.com/QubesOS/qubes-issues/issues/3548#issuecomment-375884736 
[comment 21-03-2018]:https://github.com/QubesOS/qubes-issues/issues/3548#issuecomment-375058348
[comment 06-02-2018]:https://github.com/QubesOS/qubes-issues/issues/3548#issuecomment-363554990
[documentation]:https://docs.transifex.com/setup/setting-translation-checks#section-custom-variables
[of framed links on the side/bottom bar]:https://github.com/QubesOS/qubes-issues/issues/4770 
[tool]:https://github.com/gsganden/sentence_separator
[HTML]:https://docs.transifex.com/translation/html-files
[markdown]:https://docs.transifex.com/formats/markdown 
[Already uploaded files for translation]:https://github.com/QubesOS/qubes-issues/issues/1452#issuecomment-283167774

