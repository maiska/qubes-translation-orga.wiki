Translation Guidelines 
========================
*This Guide is under construction*

If you notice a problem or some way it can be improved, please [edit the documentation][contribute]!


Questions, problems, and improvements
-------------------------------------

If you have a question about something regarding the translation, please send it to the translation [mailing list][support].
If you see that something in the translation documentation or the process itself should be fixed or improved, please [contribute] the change yourself.
To report an issue with the documentation, please follow our standard [issue reporting guidelines][issue].
(If you report an issue with the documentation, you will likely be asked to address it, unless there is a clear indication in your report that you are not willing or able to do so.)


Requirements
-----------------

To be able to translate the Qubes OS website documentation in a specific language, there should be at least two volunteers for this language already ready to contribute: one translator and one reviewer. A person can have only one role at a time for a language. Several people can be assigned to different teams.

Overview
---------
We use [Transifex](https://www.transifex.com/) to work on Qubes translations. You can make an account there to contribute to a variety of open source projects looking for translations - including us :)

How to Translate
-----------------
* make a [Transifex](https://www.transifex.com/) account
 * write an email to [qubes-translation mailing list](https://groups.google.com/forum/#!forum/qubes-translation) with the desired role and language to be translated and the name of your Transifex account
 * somebody will assign you to the group and you will receive an email (we will do it as fast as possible, but it's a manual process, so it may take a day or so - in the meantime, you can read the resources below)
 * read this guide
 * read the [Translation Conventions](https://github.com/maiska/qubes-translation-orga/wiki/Translation-Conventions) 
 * when you encounter problems, please create Transifex issues/comments or github issues in the appropriate repository (for example, if documentation is unclear, the documentation repository is the correct one) 
* if you are the first to work on a language, please start working on a language specific glosssary. For this purpose please familiarize yourself with the terms defined in the [glossary]. 

 

Translation conventions
-----------------
See [Translation Conventions](https://github.com/maiska/qubes-translation-orga/wiki/Translation-Conventions)

### A rule of thumb for translating ###

If &hellip; | Then &hellip;
------ | --------
A single character or a string of characters that looks weird or neither like an English sentence nor like an English phrase. | Do not translate it. Take it as is by just copying it.
An English sentence looks wrong. | Write a comment or issue via the Transifex interface.
There is a correct English sentence or phrase. | Translate it.
(something else) | Write a comment or issue via the Transifex interface.

### List of language-specific prefixes ###


Follow the [ISO-639 list of languages][standard-language-codes].


Transifex hints and tips
-----------------

 * Only reviewed (translated strings marked as reviewed in Transfiex) will be used as translations
 * For convenience and efficiency you can use the automatic translation from Transifex - automatic translation almost always requires some polishing, but it can significantly speed up the translation process
 * any untranslated strings will be show in English in the translated version, thus for a document to be marked successfully as translated, at least 80% of the content should translated _and_ marked as reviewed
 * Make use of the Translation Memory feature where possible in order to save time. (But if you find an incorrect translation used repeatedly, try to fix in those places - it will be removed from Translation Memory automatically once it can no longer be found in translated text)
 * Do not split a single translation sentence over multiple lines.
 * If a source sentence is split over several lines then comment on it or open a new issue via the Transifex interface. You can do this by commenting on that phrase or opening a new issue using the Transifex interface in both cases.

 * When you login:
![login](https://github.com/maiska/qubes-translation-orga/blob/master/transifex-pix/01-login.png)

 * Select your language:
![select lang](https://github.com/maiska/qubes-translation-orga/blob/master/transifex-pix/02-select-lang.png)

 * Select resources to translate:
![resources](https://github.com/maiska/qubes-translation-orga/blob/master/transifex-pix/03-select-res.png)
 
 * Start translating:
![start](https://github.com/maiska/qubes-translation-orga/blob/master/transifex-pix/04-translate.png)

 * Start reviewing:
![review](https://github.com/maiska/qubes-translation-orga/blob/master/transifex-pix/05-review.png)

 * Misc features:
![misc features](https://github.com/maiska/qubes-translation-orga/blob/master/transifex-pix/06-features.png)
Translation Teams
-----------------

Current status of the volunteers so far. Contacts (TODO)

 * hungarian: 1 
 * bulgarian: 1
 * polish: 1 
 * german: 1



FAQ
-----------------


Implementation switching mechanism
-----------------
Current repo:

https://github.com/dysfuncia/qubesos.github.io

Two branches:

1. qubes-translation: there is just the prepared changes to the current
version of the website so that translations can be incorporated

2. qubes-translation-fake-german:
If you want to create and test fake translation for the switching mechanism:
```
  cp -r news/ _qubes-translation/de/
  cp -r pages/ _qubes-translation/de/
  cp -r _doc/en/_doc/ _qubes-translation/_doc_translated/de/
  python _utils/_translation_utils/postprocess_translation.py de
_qubes-translation/_doc_translated/de/
  python _utils/_translation_utils/postprocess_translation.py de
_qubes-translation/de/news/
  python _utils/_translation_utils/postprocess_translation.py de
_qubes-translation/de/pages/
  bash _utils/_translation_utils/postprocess_translation.sh de
_qubes-translation/de/pages/
  bash _utils/_translation_utils/postprocess_translation.sh de
_qubes-translation/de/news/
  bash _utils/_translation_utils/postprocess_translation.sh de
_qubes-translation/_doc_translated/de/_doc/
``` 
+ add the new language section into architecture.yml, doc.yml and
research.yml fromt the _data directory with lang attribute accordingly

check:
```
htmlproofer ./_site   --disable-external   --checks-to-ignore
ImageCheck   --file-ignore
./_site/video-tours/index.html,./_site/de/video-tours/index.html
--url-ignore "/qubes-issues/" --log-level debug || all_ok=false`
```


[glossary]: /doc/glossary/
[issue]: /doc/reporting-bugs/
[contribute]: #how-to-contribute
[support]: qubes-translation@googlegroups.com
[version-example]: /doc/template/fedora/upgrade-25-to-26/
[standard-language-codes]: https://www.loc.gov/standards/iso639-2/php/code_list.php
