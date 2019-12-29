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
 * write an email to qubes-translation mailing list TODO with the desired role and language to be translated and a functioning Transifex account
 * somebody will assign you to the group and you will receive an email (we will do it as fast as possible, but it's a manual process, so it may take a day or so - in the meantime, you can read the resources below)
 * read this guide
 * read the translation conventions 
 * read the FAQ (TODO)
 * strive to follow the quality assurance guidelines (TODO)
 * please always create issues when encounter problems regarding the translation at the separate qubes translation repo (TODO)
 * if you are the first to work on a language, please start working on a language specific glosssary. For this purpose please familiarize yourself with the terms defined in the [glossary]. 

 

Translation conventions
-----------------
Please pay attention to the following conventions when translating the Qubes OS website:

 * Try to translate a whole paragraph at once. This way a reader can understand the whole subject matter of that paragraph better.  
 * Do NOT translate code blocks
 * Do NOT touch any weblinks or file paths. Leave them as-is.
 * Keep in mind that the documentation uses **Markdown** files as source files to translate. See Markdown Conventions in the contributing doc (TODO)
    Thus, any character string with special Markdown meaning has to be kept untranslated or to be adapted if necessary.
    See [here][daringfireball Markdown] and [here][github Markdown] for general manuals how to write in Markdown.
    Also see our [Markdown Conventions] followed in this documentation.
    Markdown is a fairly simple language, so often it will be enough just to leave any special characters like asterisks or square brackets in place.
 * Keep in mind that our files are often very technical. You should understand the general content of a file before translating it.
    If you need help then feel free to contact the trusted people of your target language via **TODO** or contact the Qubes OS team via **TODO**.
 * Use formal language.
 * Don't forget final periods etc. if given in the source phrase (unless your language has a different convention)
 * Pay attention to the differences between diacritics, apostrophes, quotation marks, backticks and so on.
 * Know the "false friends" of your language.
 * Follow the language-dependent guidelines if there are already some. If not feel free to create, edit or contribute to already exisiting ones.

Markdown specific guidelines regarding translation
-----------------

| Type | Source string | Translated string (e.g. German (de))| Note |
| ---- | ------------- | ----------------------------------- | ---- |
| **an internal server path** | /doc/path/to/some/file | /doc/path/to/some/file | Do NOT alter |
| **an external URL** | http://somewhere.on.the.internet/some/path/ | http://somewhere.on.the.internet/some/path/ |  Do NOT alter |
| **a local path** | /etc/passwd | /etc/passwd |  do NOT alter |
| **a command** | cp /etc/passwd . | cp /etc/passwd . |  do NOT alter |
| **a file excerpt** | # This is an example of<br># how to use the command<br># echo in order to print<br># "Hello!" and $hello.<br><br>echo "Hello!" $hello | **# Dies ist ein Beispiel,**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#[This is an example of]<br>**# wie man den Befehl echo**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#[how to use the command]<br>**# verwendet, um "Hello!"**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#[echo in order to print]<br>**# und $hello auszugeben.**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#["Hello!" and $hello.]<br><br>echo "Hello!" $hello | Keep commands as is. Translate comment lines by keeping the comment markers, writing the translated comment line first and appending the *un*translated comment line whereas the untranslated comment line is to be written in square brackets `[]` and there are at least five space characters between the translated comment line and the untranslated one. Do not translate identifiers and proper names. |
| **YAML header** | \-\-\-<br>layout: doc<br>title: VM Tools<br>permalink: /doc/vm-tools/<br>redirect_from:<br>- /en/doc/vm-tools/<br>- /doc/VmTools/<br>- /wiki/VmTools/<br>\-\-\- | \-\-\-<br>layout: doc<br>title: **VM-Werkzeuge**<br>permalink: /doc/vm-tools/<br>redirect_from:<br>- <br>- /doc/VmTools/<br>- /wiki/VmTools/<br>\-\-\- | From markdown header translate only the title. Do NOT alter anything else|
| **inline-style link**<br>*(no space between *`](`*)* | \[An internal file\](/doc/internal/link/to/file/) | \[**Eine interne Datei**\](/doc/internal/link/to/file/) | Do NOT alter|
| **inline-style link with title**<br>*(no space between *`](`*, but a space after the URL and before *`"`*)* | \[An internal file\](/doc/internal/link/to/file/ "Click here to get to the internal file!") | \[**Eine interne Datei**\](/doc/internal/link/to/file/ "**Klicken Sie hier, um zur internen Datei zu gelangen!**") | Do NOT alter |
| **reference-style link**<br>*(no space between *`][`* and between *`]:`*)* | \[An internal file\]\[any non-visible reference text\]<br>&hellip;<br>\[any non-visible reference text\]: /doc/internal/link/to/file/ | \[**Eine interne Datei**\]\[any non-visible reference text\]<br>&hellip;<br>\[any non-visible reference text\]: /doc/internal/link/to/file/ | Do NOT alter|
| **reference-style link without special link text** | \[An internal file\]<br>&hellip;<br>\[An internal file]: /doc/internal/link/to/file/ | \[**Eine interne Datei**\]<br>&hellip;<br>\[**Eine interne Datei**\]: /doc/internal/link/to/file/ | Do NOT alter|
| **quote** | A quote:<br>&nbsp;&nbsp;&nbsp;&nbsp;This is an "enormous"<br>&nbsp;&nbsp;&nbsp;&nbsp;quote example. | **Ein Zitat**:<br>&nbsp;&nbsp;&nbsp;&nbsp;**Dies ist ein „enormes“<br>&nbsp;&nbsp;&nbsp;&nbsp;Zitatbeispiel. (Übersetzung)** | Translate quotes, use target quotation marks if needed and append `(translation)` (with "translated" translated) to the quote in order to mark it as an translated one. |
| **leading and trailing spaces** | \* AAA<br>&nbsp;&nbsp;\* BBB<br>\* CCC<br><br>A quote:<br>&nbsp;&nbsp;&nbsp;&nbsp;This is a quote example. | \* **AAA**<br>&nbsp;&nbsp;\* **BBB**<br>\* **CCC**<br><br>**Ein Zitat**:<br>&nbsp;&nbsp;&nbsp;&nbsp;**Dies ist ein Zitatbeispiel.** | Keep them as they are by **just copying them**. |
| **[escape sequence][daringfireball backslash]** | A single backslash: \\\\ | Ein einzelner Backslash: \\\\ | Keep it as is. |
| **terms from the [glossary]** | TemplateVM,<br>DVM | TemplateVM **(»VorlageVM«)**,<br>DVM | This way, it doesn't matter if the software has been translated or not since both cases are considered. |
| **(button) labels** | Click on "Copy". | **Klicken Sie auf »**Copy**« (»Kopieren«).** | This way, it doesn't matter if the software has been translated or not since both cases are considered. |
| **underlinings** | Section Title<br>&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;<br><br>Subsection Title<br>\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\- | **Abschnittstitel**<br>**&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;**<br><br>**Unterabschnittstitel**<br>**\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-** | The number of `=` and `-` characters for underlining (sub)sections shall match the number of characters in that (sub)section title. |
| **screenshot** | \!\[edit-button-desktop\](/attachment/wiki/doc-edit/03-button2.png) | \!\[edit-button-desktop\](/attachment/wiki/doc-edit/03-button2.png) | Keep it as is. |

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
