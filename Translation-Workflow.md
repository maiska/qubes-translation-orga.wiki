## How to read this guide
This is based on the [original proposal] by [tokideveloper]. Additional suggestions stemming from localization issues' comments & by maiska are all marked with ***bold italic***. Further on the meaning of different markers to be found in this text:

* **DECISION** means that regarding a point or a suggestion there awaits a decision to be made
* **TASK** means that regarding a point or a suggestion it can be easily transformed in a single doable task by one person
* **TODO** means this is work/thought in progress

And last but not least, this is an ongoing work in progress. Please, be patient. :)

## Guidelines: 
### Welcome message?
One person may have different roles at a time and one role may be owned by different people.
When you like to get or give up a role (except translator and reviewer), tell us at the [qubes-translation mailing list][mailing list qubes-translation].
When you like to get or give up the translator or reviewer role, join the [Qubes OS translation project at Transifex][qubes on transifex].
If there are any questions you don't know whom to ask then also write to the [qubes-translation mailing list][mailing list qubes-translation].

### Roles: controller, lister, beautifier, uploader, translator, reviewer, downloader and tester


| Type | [Original Proposal] | ***New and Existing Suggestions/Questions/Discussion Topics/Tasks***| 
| ---- | ------------- | ----------------------------------- | 
| Controller |  <ul><li>watch and improve this workflow and</li><li>be available for problems, questions etc.</li></ul> | after discussing and accepting the initial baseline of this workflow and there is a consensus regarding a process if the workflow needs to change: so this role becomes obsolete? **DECISION** |
| Lister | <ul><li>update the ranking list of the most urgent webpages to translate</li><li>higher visitor access rate means higher priority</li><li>new files have to be added to the list</li><li>deleted files have no priority and thus, have to be listed below all other files</li><li>the lister has to decide which *order* seems appropriate.</li><li>has also to keep the columns `Source file path and name` and `Last commit` of the list up-to-date</li><li>needs access to information concerning visitor access rate.</li></ul> | **DECISION** This role could be omitted via scripts: <ol> <li> ~~Sort the website files on highest rank according to visitors count~~ -> **no visitor's count**</li><li> Populate and keep up to date the table - manual? if at all needed: [Translation Priority List]-> **TASK**</li><li> Upload to Transifex via REST -> **TASK** (new & old)</li><ol type="a"> <li> if file untranslated -> run through a translation API first and create first baseline translation</li> <li> assign priority/due date to files for transifex due to point 1. & 2. -> map from website ranking 2 transifex, perhaps [Transifex Client] can be useful idk </li> <li> delete obsolete files from transifex or mark as such </li><li> upload files or a diff, [comment 22-03-2018]</li><li>update table (see 2)</li><li> How to deal with diffed files? -> updated and for which there are already translations in transifex -> higher priority? highlight the differences? -> **TASK**/**DECISION**</li></ol><li>Sort on Transifex by assigning a due date/priority to translations-> **TASK** [Transifex Prio]</li><li>Due to changing documenation there should be a possibility if the translation is outdated (sync with transifex to check if there is a reviewed version, here a workflow step is needed), then mark the translation as outdated on the website and highlight the official english version with a link -> **DECISION/TASK** the same as [#2932], [Transifex Key/Value]</li><li>How can we incorporate checks for uploaded and downloaded files apart from hashes? Separate todo while reviewing and testing? **TODO**</li></ol>|
|Beautifier |<ul><li>prepare the source files for translation</li><li>check the [Translation Priority List] & decide which file to beautify first</li><li>transform into correct English following the [Markdown Conventions]</li><li>check links if they work properly</li><li>update the column `Beautified` in the [Translation Priority List]</li><li>update the official webpages if an English phrase has been proposed to be improved. (This includes proposals given at Transifex, thus, the beautifier has to watch the issues and comments there.)</li><li>full access to the Transifex Qubes project</li><li>native English speaker</li><li>ensure the Markdown conventions</li></ul> | This role could be ommited. **DECISION**<ul><li>Each sentence shall not need multiple lines and each line shall not have multiple sentences. This makes translation things much easier and leads to a cleaner solution. See also the 2nd point at the Markdown Conventions.[2]</li><li>**DECISION** do this in bulk before starting with translation at all? -> a ''Pre-Translation Phase''. After that the updated Documentation Guidelines with correct english rules/markdown conventions should just be strictly followed</li><li>it belongs to another 'work context'. maiska thinks that the translation workflow should do only one thing -- translate. Translation should take the files as they are, supposing that they are in ideal state. </li><li> **apart from:** <ul><li>Implement a Markdown Checker **TASK**</li><li>Create a Pull Request (manually?) and delegate to core Qubes members for a merge in master see [comment](https://github.com/QubesOS/qubes-issues/issues/2824#issuecomment-305138453) and [issue 4768](https://github.com/QubesOS/qubes-issues/issues/4768) **DECISION**</li><li>rephrase [comment](https://github.com/QubesOS/qubes-issues/issues/2824#issuecomment-305138453) **TODO**</li></ul></li></ul> |
|Uploader | <ul><li>keep the files uploaded to Transifex up-to-date as good as possible</li><li>check the [Translation Priority List] to decide which file to upload first</li><li>upload new beautified files if there are any</li><li>upload modified beautified files if the modification is significant </li><li>delete files uploaded to Transifex if they are not needed anymore</li><li>update the column `Uploaded version to Transifex` in the [Translation Priority List]</li><li>if there are source files at Transifex that have not been translated yet, not even partially into any language, replace them with their up-to-date versions</li><li>translations will never be up-to-date & are not officially signed: push partially or fully translated files asap </li></ul> | This role could be also ommited via scripts[1],[1452]: **DECISION**<ul><li>see point 3 in the Lister above</li><li>The Uploader could be the one running the script though? Manually? Not totally blindly automated? **DECISION**</li></ul> |
| Translator | <ul><li>a [Transifex role][Transifex Translators] needs [Transifex account] </li><li>[Translation Priority List] shows the file to translate first</li><li>translate the files  using the Transifex interface and follow the [Translation Conventions]</li><li>fully translate rather than partially</li></ul> | could be helped with pre translated files via API: **DECISION**<ul> <li>[Transifex supports](https://docs.transifex.com/setup/setting-up-machine-translation/) Google, Amazon, Microsoft, which maiska would argue against :)</li> <li>DeepL <ul> <li>costs 0.01/500 chars (donate.md=10 cents)</li><li>[Privacy Policy] is worth supporting?</li><li>maiska can pitch in for the costs if needed</li> </ul> </ul> | 
| Reviewer | <ul><li>a [Transifex role][Transifex Reviewers] needs a [Transifex account]</li><li>correct translations if necessary</li><li>[Translation Priority List](#translation-priority-list) shows which file to review first</li><li>review fully translated files first</li><li>full review a touched file </li><li>do not to review own translations</li><li>consider all [Translation Conventions] *carefully*</li></ul> | <ul><li>**DECISION** </li><li>automate the sorting of files for reviewing via REST -> **TASK**</li><li> **Translator** and **Reviewer** should not be the same person, but should share a language </li><ul> |
|Downloader |<ul><li>[Translation Priority List] shows which file to download from Transifex first</li><li>download reviewed, translated files from Transifex and put them into the correct folders with their correct file names of a *Test Branch*</li><li>update the column `Downloaded versions from Transifex` of the [Translation Priority List] </li></ul> |<ul><li>**DECISION** </li><li>This role could be omitted via scripts [1] -> **TASK**</li><li>here we should place some kind of checks ... -> **TODO**</li><li>should be the one running the script though? Manually? Not fully blindly automated?</li></ul> |
|Tester | <ul><li>check links for plausible working and naming</li><li>check the priority list [Translation Priority List] to decide which file to test first</li><li>check the translated files in the *Test branch* for plausible formattings</li><li>test all links in those files </li><li>move to or merge with the *Master branch* (i.e. getting online)</li><li>update the column `Tested` in the [Translation Priority List] </li><li>After all tests have succeeded, the tester uploads the file to the official online website. If a test fails, the tester has to comment the mistake or open an issue via the Transifex interface</li></ul>|**DECISION** Could be automated [1]:<ul><li>check the translated files in the Test branch for plausible formattings, [Markdown conventions] could we automate this in some way? (also prior to uploading to transifex) **TODO**</li><li>check links if they work properly -> could be automated -> **TASK**</li></ul> |


Footnotes:

* [1](https://github.com/QubesOS/qubes-issues/issues/2824#issuecomment-305075823)
* [2](https://github.com/QubesOS/qubes-issues/issues/2824#issuecomment-305138453)
* [1452](https://github.com/QubesOS/qubes-issues/issues/1452)



### Translation Conventions

#### See LINK todo

### ***Translation Conventions Suggestions:***

* see if anything is missing and add -> **TASK**
* port them into a Guideline as Documentation to website-> **TASK**
* is there a way to automate some of the process? -> **TASK**

### Translation Priority List

**(TO BE EXTRACTED TO ITS OWN FILE)**

The following list is sorted by priority of translation, highest proirity first.
This list is also for keeping tracking of each single file at its current version(s) (old/new, (untranslated)/(translated into languages X, Y, Z), etc.)

| Source file path and name | Last commit<br>(as a link or `(deleted)`) | Beautified<br>yes/no | Uploaded version to Transifex<br>(as a Git link) | Downloaded versions from Transifex<br>(link to original Git file with its languages of downloaded versions) | Tested<br>(languages whose translated files have been tested) |
| ------------------------- | -------------------------------------- | ---------- | ----------------------------------------- | ---------------------------------- | ---------------- |


### TASKS

* Regarding priorization there was one [already]

### ***Questions?***

* Should the translation go in pair (website & rollout a OS translation in a particular language)? not just website
* IRC channel?
* tracking of which translations are used, see possible [sollutions]


### Decided?

1. Create one separate untrusted submodule for translated files for all languages see [#2925]


[mailing list qubes-translation]: https://groups.google.com/forum/#!forum/qubes-translation
[qubes on transifex]: https://www.transifex.com/otf/qubes/
[Transifex account]: https://www.transifex.com/signup/
[Translation Priority List]: ./#Translation-Priority-List
[Translation Conventions]: ./#Translation-Conventions
[Transifex Translators]: https://docs.transifex.com/getting-started/translators
[Markdown Conventions]: https://www.qubes-os.org/doc/doc-guidelines/#markdown-conventions
[daringfireball Markdown]: https://daringfireball.net/projects/markdown/
[github Markdown]: https://help.github.com/articles/basic-writing-and-formatting-syntax/
[daringfireball backslash]: https://daringfireball.net/projects/markdown/syntax#backslash
[glossary]: https://www.qubes-os.org/doc/glossary/
[Transifex Reviewers]: https://docs.transifex.com/translation/reviewing-strings
[original proposal]:https://github.com/tokideveloper/qubes-doc/blob/translation-workflow/basics_user/translation-workflow.md
[tokideveloper]:https://github.com/tokideveloper
[Original Proposal]:https://github.com/tokideveloper/qubes-doc/blob/translation-workflow/basics_user/translation-workflow.md
[comment 22-03-2018]:https://github.com/QubesOS/qubes-issues/issues/3548#issuecomment-375143972
[Transifex Prio]:https://docs.transifex.com/api/resources
[#2932]:https://github.com/QubesOS/qubes-issues/issues/2932
[Transifex Key/Value]:https://docs.transifex.com/projects/updating-content
[Transifex supports]:https://docs.transifex.com/setup/setting-up-machine-translation/
[#2925]:https://github.com/QubesOS/qubes-issues/issues/2925
[sollutions]:https://github.com/QubesOS/qubes-issues/issues/3548#issuecomment-374210174
[already]:https://github.com/QubesOS/qubes-issues/issues/1452#issuecomment-282528290
[Privacy Policy]:https://www.deepl.com/privacy.html
[Transifex Client]:https://docs.transifex.com/client/config