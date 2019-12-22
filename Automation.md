### Automation

Here you can find issues regarding automating the translation workflow. 


#### Scripts:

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

#### From [[Translation Workflow]]

* **TODO**


### Suggested workflow and tested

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