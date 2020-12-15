Developer Notes
========================
*Overview of what is done so far*


# Overview

**Repo** with the changes to be found at: https://github.com/maiska/qubesos.github.io.testrun & https://github.com/maiska/qubes-doc.testrun

**Scripts** all the single small steps are located in **_utils/_translation_utils** @master in the main [repo](https://github.com/maiska/qubesos.github.io.testrun/tree/master/_utils/_translation_utils).
**Post processing script**:  `bash _utils/_translation_utils/post_transifex_pull.sh <LANG> _qubes-translated/<LANG> `


Here is an attempt to visualize the steps in a simpler manner. More detailed description is below the pic.
![workflow](https://github.com/maiska/qubes-translation-orga/blob/master/transifex-pix/workflow.png)

TL;DR
=====
Step 1: Prepare, create tx configuration and push:
--------------------------------


Step 1a:
---------------------------------------

Prepare files to be translated (add lang & ref attribute to frontmatter), *repeat* for every directory with new files such as news, pages or single fiels as 404.html
```
python _utils/_translation_utils/prepare_for_translation.py en /path/to/qubesos.github.io/_doc/en/ /path/to/qubesos.github.io/_utils/_translation_utils/COUNTER.txt
```

Step 1b
---------------------------------------
Preapre transifex configuration & upload locked tags for certain strings, such as liquid expressions, urls in data yml files etc.

```
bash _utils/_translation_utils/tx_config.sh
tx push -s
bash _utils/_translation_utils/prepare_tx_config_for_notranslate_tags.sh .tx/config /tmp/tx-resources-names.txt /tmp/tx-sources-filenames.txt
python -m venv /tmp/transenv
source /tmp/transenv/bin/activate
pip install -r _utils/_translation_utils/requirements_notranslate.txt
python _utils/_translation_utils/tag_strings_as_locked.py /tmp/tx-resources-names.txt /tmp/tx-sources-filenames.txt XXXX-transifex-api-key-XXXX  --debug 
deactivate 
```
* if there is a problem with pycurl see below for a quick solution


Step 2: Pull and post process translations
----------------------------

```
bash _utils/_translation_utils/tx_pull.sh de
bash _utils/_translation_utils/post_transifex_pull.sh <LANG> _qubes-translated/<LANG> 
```

**Question**: Should we delete the previous translated directory prior to pulling for a less buggy workflow, every time a clean state?

Current Issues
------

1. Finalize localization brief
2. Create short simple introductory videos for translators and reviewers for transifex
3. see if there is a way to exclude certain files for certain errors (inline HTML for example, where it is OK)
 
Current Issues DONE
----

1. Incorporate new lang switch menu from @tokidev & @andrewdavidwong DONE - merged
2. Customize markdown linter with own rules - DONE: see [section mdl linter](#markdown-linter)
 
Now a more detailed overview over the process so far:
 
Preparation Stage
--------------------
-------------------
 
Step 1
-------

**Goal**: prepare website for translated content via an implemented switching mechanism and a language drop down menu
 
**Hint**: the language dropdown menu can be disabled, if there is yet no translated content


### Major changes

*  the introduction table of contents is done via `_data/index.yml`, doc-index layout changed 
*  added new experts layout `_layouts/experts.html` 
* `_data/doc.yml` is now replaced with `_data/index.yml` 
* `pages/privacy.html` is converted to `pages/privacy.md`
* changed layout `_layouts/team.html`, `pages/team.md` does not have any html, new `_data/teamtexts.yml` 
* new `_includes/home.html` , converted `_data/home.html` to markdown `pages/home.md`, new `_data/home.yml` 
* new `_includes/news.html` , converted `_news/index.html` to markdown `news/index.md`, new sections in `_data/includes.yml` 
* new `_includes/catnews.html` , converted `news/categories/index.html` to markdown `news/categories/index.md`, sections in `_data/includes.yml`
* translatable `_includes/doc-content.hmtl`, `_layouts/intro.html` , `_layouts/post.html` , ` _includes/doc-external-warning` , `_includes/doc-translated-warning` ,`_includes/footer.html` new strings in `_data/includes.yml`_ 
* new `_include/downloads.html`, converted `pages/downloads.md` to markdown only
* pages/partners.md evtl mit sections 67658149a823bb5276b288a0566474d74272df37
* new include and yml data file for `video-tours.html`, converted to markdown only whenever possible
* new include and yml data file for `intro.md`, converted to markdown only whenever possible
* new include and yml data file for `general/style-guide.md`, converted to markdown only whenever possible
* new include and yml data file for `research.md`, converted to markdown only whenever possible
* new include and yml data file for `hcl.html`, converted to markdown only whenever possible
* new include and yml data file for `getting-started.md`, converted to markdown only whenever possible
* new include and yml data file for `canaries.md `, converted to markdown only whenever possible
* new include and yml data file for `xsa.md`, converted to markdown only whenever possible
* new include and yml data file for `security-bulletins.md`, converted to markdown only whenever possible
* new include and yml data file for `team.md`, converted to markdown only whenever possible


Step 2
-------
**Goal**: prepare website for translated content via suitable naming for transifex configuration:
1. substitute dots in a dirs' or files' names with underscores (dots are not welcomed with transifex client, cuts the name)
2. rename files with same name but different extension



Step 3
-------

**Goal**: Configure transifex mapping ready for translation: create a transifex configuration, change the contents of the script `_utils/_translation_utils/tx_config.sh` if necessary

```
bash _utils/_translation_utils/tx_config.sh
```



Step 4
-------


**Goal**: prepare transifex for translation

1. upload files to transifex via [Transifex Client] and 

```
tx push -s
```
2. prepare and upload locked tags for source files in order to restrict translating 
           markdown attributes or code in the source files which may result in unwanted errors

**Requirement**: should be run from a sandboxed separate instance f.ex., 
           because we are getting data from transifex, which although input validated, could 
           potentially contain malicous input
           

3. prepare original transifex config for processing for the locked pyrthon script

```
bash _utils/_translation_utils/prepare_tx_config_for_notranslate_tags.sh .tx/config /tmp/tx-resources-names.txt /tmp/tx-sources-filenames.txt
```

4. run locked tags python script from git root

```
python -m venv /tmp/transenv
source /tmp/transenv/bin/activate
pip install -r _utils/_translation_utils/requirements_notranslate.txt
python _utils/_translation_utils/tag_strings_as_locked.py /tmp/tx-resources-names.txt /tmp/tx-sources-filenames.txt XXXX-transifex-api-key-XXXX  --debug --manual
deactivate
```		
		
**Hint**: a log file with the uploaded strings tagged as locked are logged in */tmp/tag_as_no_translate.log* 
**Hint**: takes as **input** the **output** from point 3: `/tmp/tx-resources-names.txt /tmp/tx-sources-filenames.txt`

**Hint**: when an error occurs:

```
from pycurl import Curl, HTTP_CODE, error, WRITEFUNCTION
ImportError: pycurl: libcurl link-time ssl backend (openssl) is different from compile-time ssl backend (none/other)
```
the solution may be:
```
pip install --upgrade pip
pip uninstall pycurl
export PYCURL_SSL_LIBRARY=openssl
pip install pycurl --no-cache-dir
```

**Summary**: mark certain strings, such as urls as *locked* via rest and curl. See below for an example output in the log file

* string hashes marked tagged locked:
![login](https://github.com/maiska/qubes-translation-orga/blob/master/transifex-pix/notranslate_log.png)

### What is a notranslate tag?

*notranslate* tags: [Locking Strings on Transifex]

At this point I chose the option *replace target with source*: If this option is selected, when you add this tag to a source string, then the system automatically copies the source to the translation string area This means that the untranslated strings are translated and for the already translated strings, the current translation is replaced by the corresponding source text.

*locked* tags: [Locking Strings on Transifex]

**locked**: When you tag a string with locked, the translator can't make edits to translations in the translation box. This is useful when you want to make sure a particular existing translation should not be modified anymore by translators.
also locked option: it is incorporated in the script

further settings that are not visible in the moment from the Qubes project on Transifex include: [Translation Checks]

For example one can set warning messages for notranslate tagged strings or others as well 

* locked tag in [Transifex]:
![login](https://github.com/maiska/qubes-translation-orga/blob/master/transifex-pix/locked.png)
  
  
* notranslate tag in [Transifex]:
![login](https://github.com/maiska/qubes-translation-orga/blob/master/transifex-pix/notranslate.png)
  
  
* notranslate settings in [Transifex]:
![login](https://github.com/maiska/qubes-translation-orga/blob/master/transifex-pix/notranslate_settings.png)


Translation worflow stage
-------------------------
----------------------------

Step 1
-------

**Goal**: prepare directory structure for translated content, here there is a symlink created, because collections cannot handle yml files so that one can access them as one does with _doc documents, see github issue (commit: *b0d942064c71153074e7226bda74f314fe1331c9*)


Step 2
-------


**Goal**: pull translated files from transifex

**Result**: pull *all* of the files regardless if translated or not

~~**Requirements**: reviewed mode or developer mode?, see below for further information, minimum percentage of translated content should be 80% ?~~

~~*((Remark by ToKi: Minimum percentage of translated content in general should be 0 (see my remark below). Instead, we want to wait for a minimum set of files translated fully or almost fully before we enable the corresponding language, right? See [here](https://github.com/QubesOS/qubes-issues/issues/2930#issuecomment-375045631).))*~~

~~Answer by maiska: I Suggest that we keep the translation rolling with some amount of traslated content, not waiting for the 'full' translation, because in continuous mode it will have some 'holes' and we have to deal with it, it's noisy data. But i do not have strong opinion about this issue either~~

~~*((Answer by ToKi: I prefer a minimum translated of 0% (which means that all pages should be online, regardless of their percentage translated) since there is the following problem: Assume a page X being translated to 80%, so you download it from Transifex and push it online. Now, a contributor adds a few sentences to the English version. The amount being translated will drop to 78% or so and as such, it will not be pushed online anymore (error 404 if a user opens the page from a bookmark). That's annoying IMHO.))*~~


An example run would be:

```
tx pull -l de --mode reviewed -d --traceback -r qubes.*_doc* > /tmp/tx_pull_.log 
```


#### Transifex documentation
https://docs.transifex.com/client/pull

* local translation files will be updated
* new files will be created 
* By default, the downloaded files will have translation strings that are either translated or translated and reviewed. So which exactly?
* `--minimum-perc=MINIMUM_PERC`: Specify the minimum translation completion threshold required in order for a file to be downloaded.
* `-b branchname` interesting
* `--mode reviewed`: The files will include reviewed strings in the translation language. All other strings will either be empty or in the source language **depending on the file format**.
* **html** files: In case a segment has not been translated, the corresponding source string will be used instead, so that the resulting document will be complete, even though partially translated, see https://docs.transifex.com/formats/html
* **yml **files:  did not understand which mode is which https://docs.transifex.com/formats/yaml
* **markdown** file: The following table outlines what occurs to untranslated, unreviewed and un-proofread strings when using the API, CLI or UI to manipulate translation files:  
![login](https://cdn.transifex.com/docs-images/githubmarkdown.jpg)
~~* `--mode developer`: The files downloaded will be compatible with the i18n support of the development framework you’re using. This is the default mode when you run tx pull. Use this mode when you intend to use the file e.g. in **production**. This mode **auto-fills empty translations with the source language text for most of the file formats we support**, which is critical in the case of file formats that require all translations to be non-empty.~~ 



Step 3
-------
                                                               
**Goal**: Postprocess pulled files from transifex:

#### Step 3.1

1. create mapping for the extracted strings from the news directory and the two index.html files:
   
```
bash _utils/_translation_utils/prepare_tx_config_postprocess.sh .tx/config /tmp/tx-mapping
```
**Summary**: a bash script that removes the not needed lines of *.tx/config* so that only a mapping original -> translated file is saved


#### Step 3.2

1. postprocess relative links in the translated files [html, md, yml] prepending the translated language, if the file with the respective url is indeed translated
 
```
 python _utils/_translation_utils/postprocess_translation.py de _qubes-translated/de/ /tmp/tx-mapping  /tmp/translated_href_urls.txt --yml 
```
**Hint**: takes as an **input** the **output** from Step 3.1: `/tmp/tx-mapping` and writes to `/tmp/translated_href_urls.txt`

**Summary**:  altered postprocess_translation.py to alter only the internal links which belong to translated/downloaded via tx client files. This script also goes over yml files with pre-specified keys and copies the original values according to the previous requirement. The script depends on a 'cleaned up' version of the *.tx/config* file containing the mapping from original to translated files. 

#### Step 3.3

1. postprocess internal urls in html files (bash is better than python imo for html tags search & destroy tasks), as Step 3.2
 
```
bash _utils/_translation_utils/postprocess_translation.sh de _qubes-translated/de/ /tmp/translated_href_urls.txt
```
**Hint**: takes as **input** the **output** from Step 3.2 `/tmp/translated_href_urls.txt`

**Summary**: enhanced and the `postprocess_translation.sh` script to incorporate changes only for internal links belonging to files already translated/downloaded via tx client

*((Remark by ToKi: IMHO, prepending the translation language code should be done **regardless** whether the respective page has been translated or not. Also, all pages of all provided translation languages should go online regardless whether they have been translated to X percent or not. This is (a lot?) easier to implement IMHO. Also, the visitor will not need to switch the language again and again but only once.* 
*Let me explain it by the following example: Imagine three doc pages A, B and C and assume that only A and C are available on German. Now, imagine a user visiting page A on English. Now, the user switches to German. Still reading page A (this time in German), they click on a link leading to page B. Since B is only available on English, the link leads to the English version (as displayed at the lang switch. BTW: The user will be surprised at this moment!). Now, on page B, let us assume that the user finds a link to page C. Since the current language is English, the link leads to the English version of page C. Now, on page C, the user could switch back to German but (1) Does the user expect this possibility? (2) Will the user have the patience to look at/into the lang switch each time they click on a link? **The switch works like a stateful machine IMHO and that state should not change without the user's permission.** Concerning the problem that page B has not been translated at all: English contents on a "translated" page could irritate the user in general, so, a simple translated hint on the page could help: "This page may contain untranslated content".))*

Answer by maiska: I see this issue differently, as in my opinion it should be clear for the user if the they are on an official, community or translated content. Thus enforcing the user to switch languages will make clear the difference and more so at the beginning of the translation workflow. 

*((Answer by ToKi: Whether it is official or community content can be implemented via a YAML front matter switch and a layout that shows an appropriate line. I'm not sure if enforcing the user to switch languages will make clear the difference. The already existing banner saying "Warning! This is untranslated content etc." should do the work. Enforcing the user is just annoying IMHO.))*


Continuous translation stage (current)
--------------------
----------------------------
Step 1
-------
**Goal**: Push new changes

1. Change an existing document: `tx push -s`
2. Delete an existing document: 

```
tx delete -r <project_slug>.<resource_slug>
```
3. Add a document: see Step 3 of the Preparation Stage & `tx push -s`
4. Confirm that the new changes are being reflected onto Transifex

Step 2
-------

**Goal**: Perform postprocessing
 
After translation perform Step 2 & 3 of the Translation worflow stage, including adding an id for every markdown header in the translated files, solution provided by @tokidev


Step 3
-------

**Goal**: Build the site via:

```
bundle exec jekyll b
```

*((Remark by ToKi: I guess (in contrast to the line above) GitHub Pages (re-)starts rendering MD files to HTML files automatically each time a file has been modified/created/deleted, right? Will this behavior disturb us?))*

Answer by maiska: IMO not, because the changes will be commited from the core qubes-os team (or by a routine workflow but still not permanently but in a cicle) and thus on purpose. 

*((Answer by ToKi: Ah, okay, I thought it should [run via Travis](https://github.com/QubesOS/qubes-issues/issues/2925#issuecomment-375909239).))*


Step 4
-------
**Goal**: Perform check on the built site via:
```
htmlproofer ./_site   --disable-external   --checks-to-ignore ImageCheck   --file-ignore ./_site/video-tours/index.html,./_site/de/video-tours/index.html --url-ignore "/qubes-issues/" --log-level debug 2&> /tmp/html.output 
```

Step 5
-------
**Goal**: Fix internal reference errors as a last resort, if there are still errors with links to in page headers


The **problem** that usually occurs right now is that whenever there is an internal link to a Heading in a translated file say like `/de/doc/something#some-heading` it will be marked as an error if the `#Some Heading` in the file with the permlink `/de/doc/something` is translated to `#Irgendein Header`. The link should thus be `/de/doc/something#irgendein-header`. I started a script that cross references the links and addresses this issue, substituting a the original link with the translated subsection if it finds it.

The solution to this problem run in Step 2, this one is last resort.

Last resort solution is quick and dirty: whenever htmlproofer outputs an error, a script cuts from the dead link the part after **#**. If it is linking to the current page, the link is just substituted with the permalink of the current page. However this is currently done only for unprocessed original markdown files.
 
```
python _utils/_translation_utils/postprocess_htmlproofer.py de /tmp/html.output _qubes-translated/de/
```

**Hint**: takes as **input** the **output** from Step 4: `/tmp/html.output `

~~As a last resort if there are still errors, one could just erase the erroneous downloaded translated files or right away the errorenous `<a href>` in the generated page residing in `./_site` and substitute it with the main pege, but has to traverse yet again all the translated links to get rid of the language from the urls of the deleted translated files: yet another task I am working on in the background.~~

~~If there are still errors, try erasing the translation directory and try again the whole procedure and see what happens.~~

~~*((Remark by ToKi: [Here](https://github.com/QubesOS/qubes-issues/issues/3547#issuecomment-608995912) is a different solution for this problem.))*~~

~~Answer by maiska: I will have a look at it laterz. Thank you for the suggestion!~~ 


## Markdown Linter

The idea behind usind a linter for mardown is to have a shot in a more structured documentation, that can be more reliably checked for faulty translation in code snippets.

The current tool in use is a gem and can be installed with `gem insgtall mdl`.

The current configuration used to lint the documentation is 

```
rules "MD003", "MD004", "MD005", "MD006", "MD007", "MD010", "MD011", "MD012", "MD018", "MD019", "MD020", "MD021", "MD022", "MD023", "MD030", "MD031", "MD033", "MD034", "MD035", "MD039", "MD040", "MD046" 
ignore_front_matter true
code_block_style indented
```

#### mdl TODOs

* see if there is a way to exclude certain files for certain errors (inline HTML for example, where it is OK)

Further & ToDos
--------------------
--------------------

My recommandations based on my experience with jekyll/markdown and liquid and postprocessing translations:

1. Enforce strict markdown rules. So in that way we can ensure that for example code blocks are unaltered, and in the case of differences can just copy the original one. For example all code blocks should be enclosed in ~ ~
2. 1. ALWAYS put code/conf/cmd inside ~ ~ for preparing to be able to be automatically parced as a code snippet, even if it is just one line. Thus we can enforce no change with commands/faking 
3. all marked/high-lighted technical related terminology such as `gpk-application` with one \` should go to ```gpk-application```, with 3x\`: has the same effect, can be automatically processed with less ambiguity
4. always put links at the bottom of the file and 
5. Thus one can have a chance at
* reformat the documentation 
* enforce the above stated rules
* preserve code segments from original into translated file
* check for links being links when downloading via transifex


6. ~~Get rid of html wherever it is possible and get it trough includes and layouts and turn to clean markdown.~~
~~Problematic files are such as:~~
```
en/_doc/user-documentation/hardware/hcl.html
en/_doc/developer-documentation/general/style-guide.md
en/_doc/introduction/intro.md
en/_doc/introduction/video-tours.html
en/_doc/introduction/experts.md
pages/downloads
pages/partners
en/_doc/developer-documentation/system/gui.md
en/_doc/user-documentation/reference/research.md
en/_doc/project-security/canaries.md
en/_doc/project-security/xsa.md
en/_doc/project-security/security-bulletins.md
```


7. ~~**tag as locked python script**: add the option of reviewing strings to be tagged as no translate and prompt the user for a decision if they would like to tag them also as locked (meaning the strings cannot be changed from a translator) This can be useful for interal urls that are not to be changed.~~
8. ~~**tag as no locked python script**: add the option that the script can take a text file as input containing certain patterns that have to be tagged as notranslate/locked. Create an issue and link here.~~ 
9. think of some way to automatically test this workflow or whatever
11. **[machine translation]**: [KANTAN MT]: based in Dublin, Ireland, are compliant with GDPR, not google, [supported by Transifex]


Before translation go live:
--------------------
----------------------------

1. Clean up the qubes os transifex project vocabularies
2. Mark the uploaded files in [Priority list] as urgent
3. Update the Translation Guidelines 
4. Create a FAQ 
5. Create a glossary
6. Create github issue label translation 
7. Create translation issue template 
8. Create language specific documentation file inside the qubes-translation submodule for the specific language to be maintained by translators as a README.md Refer to it from the general language specific guidelines 
9. Update the general contribution guidelines 
10. Create a localization brief
11. Create vids



### Useful transifex links:

1. [Customize transifex]



[qubes on transifex]: https://www.transifex.com/otf/qubes/
[Transifex account]: https://www.transifex.com/signup/
[Markdown Conventions]: https://www.qubes-os.org/doc/doc-guidelines/#markdown-conventions
[daringfireball Markdown]: https://daringfireball.net/projects/markdown/
[github Markdown]: https://help.github.com/articles/basic-writing-and-formatting-syntax/
[daringfireball backslash]: https://daringfireball.net/projects/markdown/syntax#backslash
[Transifex Client]:https://docs.transifex.com/client/config
[Transifex]:https://www.transifex.com
[Translation Checks]:https://docs.transifex.com/translation-checks/setting-translation-checks
[Locking Strings on Transifex]:https://docs.transifex.com/projects/preventing-resource-edits#locking-strings
[KANTAN MT]:https://kantanmt.com/privacy.php
[supported by Transifex]:https://docs.transifex.com/machine-translation/working-with-kantan-mt
[machine translation]:https://docs.transifex.com/machine-translation/setting-up-machine-translation
[Priority list]:https://github.com/maiska/qubes-translation-orga/wiki/Translation-Priority-List
[Customize transifex]:https://www.transifex.com/blog/2013/customize-translation-checks-for-your-files/]