History and documentation log
========================

Here you can find sdverse issues, questions, resources concerning the process of polishing up Translation of Qubes OS 

# Transifex
--------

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

### Tasks

- assign categories to resources for easy mapping in the repo dir?
- force unified translation [of framed links on the side/bottom bar] across all content

### Workflow

1. you can add an additional step after translation beyond Review: Proofread (under settings/workflow)
2. Translation Checks could be useful according to [documentation]: you can define custom placeholders tied to a file format. The problem is I do not see any left sided menu in Transifex **TODO**

### Problems

1. Dealing with html files as described [comment 06-02-2018]. Partial solution: see [[Workflow]] point 2 above
2. Dealing with yaml as described [comment 21-03-2018]
3. Renaming files before uploading, [comment 24-03-2018] -> perhaps do not rename, but assign a predefined [category], should be viewable/traversable also via [api].


# Jekyll
-----
### Tasks, ideas

1. add liquid expressions to yaml, [comment 6-2-2018]
2. add translated content disclaimer, or find the current one, [comment 9-2-2018] and [comment 27-5-2019]:
	- Create new layout(s) for translated pages, including a disclaimer about our inability to evaluate content in languages we can't read -> **TASK** ??
	- [Relevant code changes]: @andrewdavidwong *Instead of having a separate layout for this, I've moved the translation warning into an include, which will appear whenever translated: yes appears in the YAML header of the document.*
3. introduce signed commits for verified translation, [comment 6-2-2018]
4. [comment 26-5-2017]
5. [basic langswitch prototype]
6. [Xen Language policy] and [example in spanish] for technical terms. See also the following [discussion].
7. Keep 404 untranslated for simplicity reasons, [comment 28-1-2019]


### Open questions:

1. [Handling of transliterations, phonetic transcriptions, acronyms]
2. [Translations of attachments]: leave atttachments untranslated and close the issues? imo (@maiska) we do not need this

### Todos:

1. create small, clearly defined tasks and assign priorities


### Jekyll Plugins

1. From [Jekyll Resources](https://jekyllrb.com/resources/) there are a few plugin listings:
	- the most recent starred 31 is [polyglot](https://github.com/untra/polyglot)
	- others's last commits date back to 2014, 2016, 2018  
2. Another option is [multi language plugin](https://github.com/kurtsson/jekyll-multiple-languages-plugin)


# Useful Resources
-----

* [github-flavored markdown](https://help.github.com/en/articles/basic-writing-and-formatting-syntax) 
* [github jekyll](https://help.github.com/en/articles/configuring-jekyll#front-matter-is-required)
* script for separating each sentences of a file on a new line [sentence_separator](https://github.com/gsganden/sentence_separator)
* [conversion](https://github.com/QubesOS/qubes-issues/issues/2639#issuecomment-280773543) markdown<=>json

# Automating the translation workflow
----


Here you can find issues regarding automating the translation workflow. 


### Requirements:
#### Scripting

* One repo for all translated languages, see [comment 22-03-2018], 
* but automation scripts should be placed in [utils dir].
    - requirements from [comment 20-03-2018]: 
        + download new content from transifex, 
        + prepend and/or validate frontmatter (layout, urls, redirect etc - to make sure it wont hijack content from other language, especially English), 
        + then commit to repository with translated content.
* Existing scripts
    - check for broken links
    - check for wrong camel links
    - spellcheck
    - fix old links
    - fix zero width space
* Further possible requirements:
    - [1]
    - [file structure check post translation]
    - [unwrap docs for translation], be wary of [code blocks] and just read the whole previous discussion if needed, also see [[Useful Resources]]
    - [proposed procesing of files]
    - fetch translated files via transifex api vs [#2926 Give Transifex push access to the new submodule for uploading translated files]
    - [#2927 Extend update-submodules script to cover translated pages], resides in [utils dir]
    - [update language switching mechanism]


#### Synchronization:

* [semi-automated]
* [#2926 Give Transifex push access to the new submodule for uploading translated files] -> just fetch via script and transifex api?

#### Markdown, HTML specifics useful:

* [HTML Headings]

#### Problems:

* [translating fragments]

#### Further ideas:

* Automating also using travis? Pipelines?

#### Needs clarification

* [comment 23-03-2018]
* [comment 20-03-2018] - one repo with different branches perhaps?


### Suggested workflow 

1. qubes-os repository: always checkout recursively a new branch

2. switiching mechanism mergen

3. create ref and lang for doc and pages for main language english in main repository: DONE

    ```
    python _utils/_translation_utils/add_lang_and_ref.py en _doc/en/_doc/ /home/user/CURRENT/current-submodules-all/qubesos.github.io/_utils/_translation_utils/COUNTER.txt
    
    python _utils/_translation_utils/add_lang_and_ref.py en pages/ /home/user/CURRENT/current-submodules-all/qubesos.github.io/_utils/_translation_utils/COUNTER.txt
    ````

4. copy the created files to the languages subdirectories

    ```
    cp -r pages/ _qubes-translated/lang/
    cp -r pages/ _qubes-translated/de/
    cp -r _doc/en/_doc/ _qubes-translated/_doc_translated/lang/
    cp -r _doc/en/_doc/ _qubes-translated/_doc_translated/de/
    ```

5. upload to transifex

    1. ```mkdir .tx```
    2. ```vim .tx/config``` with contents
        ````
        [main]
        host = https://www.transifex.com
        ````
    3. log into transifex and under settings create an API token
    4. when using tx client you will be prompted for it
    5. ```tx config mapping-bulk -p qubes --source-language en --type GITHUBMARKDOWN -f '.md' -d --source-file-dir _doc/en --expression '_doc/<lang>/{filepath}/{filename}{extension}' --execute```
    6. ```tx config mapping-bulk -p qubes --source-language en --type GITHUBMARKDOWN -f '.md' -d --source-file-dir en/pages --expression '<lang>/pages/{filepath}/{filename}{extension}' --execute```
    7. ```sed -i 's/_doc_en__docg' .tx/config//```
    8. ```tx push -s```

6. Download from transifex

    1. ```tx pull -l de --mode reviewed --minimum-perc=80```
        (The files will include reviewed strings in the translation language. All other strings will either be empty or in the source language depending on the file format.) see https://docs.transifex.com/clien/pull/
    2. minimum_perc=80 #minimum percentage of translated strings
    3. ```--disable-overwrite``` ? will not replace existing translation files with new ones
    4. -> downloads only marked as reviewed strings and fills in with original content when untranslated
    5. traverse `$lang` & replace `lang:en` with `lang:$lang` and add `$lang` to relative urls
        1. ```python _utils/_translation_utils/add_lang_to_relative_urls_and_permalink.py de de/pages/```
        2. ```python _utils/_translation_utils/add_lang_to_relative_urls_and_permalink.py de _doc/de/_doc/```
        3. use as a script only on downloads because of liquid shit: ```sed -i 's/href=\"/href=\"\/de\g' de/pages/downloads.md```
        4. ```add_lang_to_relative_url_file.sh de de/pageds/downloads.md```
    6. add `to _config.yml` if not already added:
        ```
        include:
        - _doc/lang/_doc
        - _doc
        - _doc/lang
        ```

7. travis integration

8. create pull request



[comment 22-03-2018]: https://github.com/QubesOS/qubes-issues/issues/2925#issuecomment-375133829
[utils dir]: https://github.com/QubesOS/qubesos.github.io/tree/master/_utils
[1]: https://github.com/QubesOS/qubes-issues/issues/3548#issuecomment-364476268
[comment 20-03-2018]: https://github.com/QubesOS/qubes-issues/issues/2925#issuecomment-374633815
[file structure check post translation]: https://github.com/QubesOS/qubes-issues/issues/3548#issuecomment-375065847
[unwrap docs for translation]: https://github.com/QubesOS/qubes-issues/issues/2639#issuecomment-478276492
[code blocks]: https://github.com/QubesOS/qubes-issues/issues/2639#issuecomment-478277618
[proposed procesing of files]: https://github.com/QubesOS/qubes-issues/issues/2925#issuecomment-374692323
[#2926 Give Transifex push access to the new submodule for uploading translated files]: https://github.com/QubesOS/qubes-issues/issues/2926
[#2927 Extend update-submodules script to cover translated pages]: https://github.com/QubesOS/qubes-issues/issues/2927
[update language switching mechanism]: https://github.com/QubesOS/qubes-issues/issues/2930#issuecomment-316965383
[semi-automated]: https://github.com/QubesOS/qubes-issues/issues/2639#issuecomment-445507156
[#2926 Give Transifex push access to the new submodule for uploading translated files]: https://github.com/QubesOS/qubes-issues/issues/2926
[HTML Headings]: https://github.com/QubesOS/qubes-issues/issues/2925#issuecomment-375453122
[translating fragments]: https://github.com/QubesOS/qubes-issues/issues/3547#issuecomment-374270155
[comment 23-03-2018]: https://github.com/QubesOS/qubes-issues/issues/2925#issuecomment-375784928
[comment 20-03-2018]: https://github.com/QubesOS/qubes-issues/issues/2925#issuecomment-374628321
[multi language plugin]:https://github.com/kurtsson/jekyll-multiple-languages-plugin
[polyglot]:https://github.com/untra/polyglot
[Jekyll Resources]:https://jekyllrb.com/resources/
[Translations of attachments]:https://github.com/QubesOS/qubes-issues/issues/4771
[Handling of transliterations, phonetic transcriptions, acronyms]:https://github.com/QubesOS/qubes-issues/issues/3931
[comment 28-1-2019]:https://github.com/QubesOS/qubes-issues/issues/4769#issuecomment-458258620
[discussion]:https://github.com/QubesOS/qubes-issues/issues/3931
[Xen Language policy]:https://wiki.xenproject.org/wiki/Help:Language_policy
[example in spanish]:https://wiki.xenproject.org/wiki/Xen_Overview/es
[basic langswitch prototype]:https://github.com/tokideveloper/langswitch-prototype
[comment 26-5-2017]:https://github.com/QubesOS/qubes-issues/issues/2652#issuecomment-304286327
[Relevant code changes]:https://github.com/QubesOS/qubesos.github.io/commit/2377d1c48843d7be3d3006fdd27daeefad9da4d0
[comment 27-5-2019]:https://github.com/QubesOS/qubes-issues/issues/2932#issuecomment-496054616
[comment 9-2-2018]:https://github.com/QubesOS/qubes-issues/issues/3548#issuecomment-364476268
[comment 6-2-2018]:https://github.com/QubesOS/qubes-issues/issues/3548#issuecomment-363555934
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

