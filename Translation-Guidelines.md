Translation Guidelines 
======================

*This Guide is under construction*

If you notice a problem or some way it can be improved, please [edit the documentation][contribute]!


Overview
--------

We use [Transifex] to work on Qubes translations. You can make an account there to contribute to a variety of open source projects looking for translations - including us :)



Requirements
------------

To be able to translate the Qubes OS website documentation in a specific language, there should be at least two volunteers for this language already ready to contribute: one translator and one reviewer. A person can have only one role at a time for a language. Several people can be assigned to different teams. But both reviewers and translators can be coordinators/maintainers/responsible for a certain language.

### Roles

| Role | Tasks |
| ---- | ------------- |
| Translator | <ul><li>a [Transifex translator role][Transifex Translators] needs a [Transifex account]</li><li>the [Translation Priority List] shows the files to translate first</li><li>translate the files using the Transifex interface and follow the [Translation Guidelines]</li><li>translate fully rather than partially</li><li>you may use machine translation carefully as a base to speed up work</li></ul> |
| Reviewer | <ul><li>a [Transifex reviewer role][Transifex Reviewers] needs a [Transifex account]</li><li>correct translations if necessary</li><li>the [Translation Priority List] shows which files to review first</li><li>review fully translated files first</li><li>do not review own translations</li><li>consider all [Translation Guidelines] *carefully*</li><li>**Translator** and **Reviewer** for a given language and string should not be the same person</li></ul> |


How to start
------------

* Make a [Transifex] account.
* Subscribe to the qubes-translation [mailing list][support] ~~and preferably also to the qubes-users [mailing list][qubes-users]~~.
* Write an email to the qubes-translation [mailing list][support], briefly introducing yourself and the the desired role and language(s) to be translated and the name of your Transifex account. **TODO**: Isn't this a step already in Transifex?
* Somebody will assign you to the group and you will receive an email (we will do it as fast as possible, but it's a manual process, so it may take a day or so - in the meantime, you can read the resources below).
* Read this guide.
* Read the [Code of Conduct].
* If you are the first to work on a language, please start working on the language specific glossary.
  For this purpose please familiarize yourself with the terms defined in the [glossary].



Translation conventions
-----------------------

This list is based on the [original proposal] by [tokideveloper].

Please pay attention to the following conventions when translating the website of Qubes OS:

1.  Keep in mind that this list here may be updated in the future.
    So, you may have a look at it from time to time.
2.  Check the [Translation Priority List] to see which resources are the most important to translate.
3.  Prioritize translating upper strings over lower ones.
4.  Have a look at the web page of the file you are going to translate. **TODO**: How to find the right page.
5.  On the [documentation index page] (**TODO**: add the appropriate Transifex link here):
    - Only translate an item of the doc index if and only if the related page has been translated fully or almost fully.
    - Translate both the index item and the related page title the same way if they are equal.
6.  Currently, pictures are not to be translated.
    In order to help understanding the words in these pictures, place those words into braces after their translations like this:
    ... an application VM (AppVM) connects to a firewall VM (FirewallVM)...
7.  Try to translate a whole paragraph at once - it makes paragraphs more coherent and readable.
8.  Make use of the Translation Memory feature (see the suggestions on the right side of the Transifex Editor) where possible in order to save time.
9.  The translations will go live as soon as possible (in most cases in an automated way, but corner cases may happen) after a successful review.
    You may have a look at the result in corner cases.
10. Keep in mind that our files are very technical and often use a lot of technical jargon.
    It is best to read the whole file before starting a translation to make sure you understand its meaning.
    If you are not sure what a specific phrase in the English version means then feel encouraged to ask ~~the qubes-users [mailing list][qubes-users] or~~ on the [`qubes-translation` mailing list][support].
11. Do not translate any code in code blocks - only comments should be translated as shown below.
    If in doubt which part of the code block is a comment, consult the [`qubes-translation` mailing list][support].
12. Do NOT touch any weblinks or file paths.
    Leave them as-is.
13. Keep in mind that the Qubes OS documentation uses **Markdown** files (and a few YAML files) as source files to translate.
    Thus, any character string with special Markdown meaning has to be kept untranslated or to be adapted if necessary.
    See [daringfireball Markdown] and [github Markdown] for general manuals how to write in Markdown.
    Also see our Translation Guidelines followed in this documentation.
    Markdown is a fairly simple language, so often it will be enough just to leave any special characters like asterisks or square brackets in place.
14. Do not split a single translation sentence over multiple lines. (This should not be possible when using the Transifex Editor.)
15. If a source sentence is split over several lines in a Markdown file then comment on it or open a new issue via the Transifex Editor.
    Exceptions are code blocks.
16. If there are multiple source sentences in a single line in a Markdown file then comment on it or open a new issue via the Transifex Editor.
    Exceptions are code blocks.
17. Translate a file line-by-line with respect to the context.
    Do not translate random lines without regarding the context.
18. Use formal and polite language.
19. Do not forget final periods etc. if given in the source phrase (unless it would be contrary to your language's punctuation rules).
20. Pay attention to the differences between diacritics, apostrophes, quotation marks, backticks and so on, especially in code.
21. Know the "false friends" of your language.
22. ~~Follow language-dependent guidelines you should work out in advance and write them down on a new page here.
    (E.g. in German, a typical question is about which quotation marks to use: either `„“` or `»«`.)
    Those guidelines should be specified in advance and written down on this page in the following lines in the *translated* versions of the page.~~



### Guidelines

| Type | Source string | Translated string (e.g. German (de))| Note |
| ---- | ------------- | ----------------------------------- | ---- |
| **an external URL** | http://somewhere.on.the.internet/some/path/ | http://somewhere.on.the.internet/some/path/ | Keep it as is. |
| **a local path** | /etc/passwd | /etc/passwd | Keep it as is. |
| **a command** | cp /etc/passwd . | cp /etc/passwd . | Keep it as is. |
| **a file excerpt** | # This is an example of<br># how to use the command<br># echo in order to print<br># "Hello!" and $hello.<br><br>echo "Hello!" $hello | **# Dies ist ein Beispiel,**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#[This is an example of]<br>**# wie man den Befehl echo**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#[how to use the command]<br>**# verwendet, um "Hello!"**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#[echo in order to print]<br>**# und $hello auszugeben.**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#["Hello!" and $hello.]<br><br>echo "Hello!" $hello | Keep commands as is. Translate comment lines by keeping the comment markers, writing the translated comment line first and appending the *un*translated comment line whereas the untranslated comment line is to be written in square brackets `[]` and there are at least five space characters between the translated comment line and the untranslated one. Do not translate identifiers and proper names. |
| **YAML front matter** | \-\-\-<br>layout: doc<br>title: VM Tools<br>permalink: /doc/vm-tools/<br>redirect_from:<br>- /en/doc/vm-tools/<br>- /doc/VmTools/<br>- /wiki/VmTools/<br>\-\-\- | \-\-\-<br>layout: doc<br>title: **VM-Werkzeuge**<br>permalink: /doc/vm-tools/<br>redirect_from:<br>- /en/doc/vm-tools/<br>- /doc/VmTools/<br>- /wiki/VmTools/<br>\-\-\- | Only translate the title. |
| **inline-style link**<br>*(no space between *`](`*)* | \[An internal file\](/doc/internal/link/to/file/) | \[**Eine interne Datei**\](/doc/internal/link/to/file/) | |
| **inline-style link with title**<br>*(no space between *`](`*, but a space after the URL and before *`"`*)* | \[An internal file\](/doc/internal/link/to/file/ "Click here to get to the internal file!") | \[**Eine interne Datei**\](/doc/internal/link/to/file/ "**Klicken Sie hier, um zur internen Datei zu gelangen!**") | |
| **reference-style link**<br>*(no space between *`][`* and between *`]:`*)* | \[An internal file\]\[any non-visible reference text\]<br>&hellip;<br>\[any non-visible reference text\]: /doc/internal/link/to/file/ | \[**Eine interne Datei**\]\[any non-visible reference text\]<br>&hellip;<br>\[any non-visible reference text\]: /doc/internal/link/to/file/ | |
| **reference-style link without special link text** | \[An internal file\]<br>&hellip;<br>\[An internal file]: /doc/internal/link/to/file/ | \[**Eine interne Datei**\]<br>&hellip;<br>\[**Eine interne Datei**\]: /doc/internal/link/to/file/ | |
| **quote** | A quote:<br>&nbsp;&nbsp;&nbsp;&nbsp;This is an "enormous"<br>&nbsp;&nbsp;&nbsp;&nbsp;quote example. | **Ein Zitat**:<br>&nbsp;&nbsp;&nbsp;&nbsp;**Dies ist ein „enormes“<br>&nbsp;&nbsp;&nbsp;&nbsp;Zitatbeispiel. (Übersetzung)** | Translate quotes, use target quotation marks if needed and append `(translation)` (with "translated" translated) to the quote in order to mark it as an translated one. |
| **leading and trailing spaces** | \* AAA<br>&nbsp;&nbsp;\* BBB<br>\* CCC<br><br>A quote:<br>&nbsp;&nbsp;&nbsp;&nbsp;This is a quote example. | \* **AAA**<br>&nbsp;&nbsp;\* **BBB**<br>\* **CCC**<br><br>**Ein Zitat**:<br>&nbsp;&nbsp;&nbsp;&nbsp;**Dies ist ein Zitatbeispiel.** | Keep them as they are by **just copying them**. |
| **[escape sequence][daringfireball backslash]** | A single backslash: \\\\ | Ein einzelner Backslash: \\\\ | Keep it as is. |
| **terms from the [glossary]** | TemplateVM,<br>DVM | TemplateVM **(„VorlageVM“)**,<br>DVM | This way, it doesn't matter if the software has been translated or not since both cases are considered. |
| **(button) labels** | Click on "Copy". | **Klicken Sie auf „**Copy**“ („Kopieren“).** | This way, it doesn't matter if the software has been translated or not since both cases are considered. |
| **underlinings** | Section Title<br>&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;<br><br>Subsection Title<br>\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\- | **Abschnittstitel**<br>**&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;&#61;**<br><br>**Unterabschnittstitel**<br>**\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-\-** | The number of `=` and `-` characters for underlining (sub)sections shall match the number of characters in that (sub)section title and must be at least 3. |
| **screenshot** | \!\[edit-button-desktop\](/attachment/wiki/doc-edit/03-button2.png) | \!\[edit-button-desktop\](/attachment/wiki/doc-edit/03-button2.png) | Keep it as is. |


### Rules of thumb for translators and reviewers ###

If &hellip; | Then &hellip; | Example | Explanation
----------- | ------------- | --------| -----------
A single character or a string of characters that looks weird or neither like an English sentence  nor like an English phrase. | Do not translate it. Take it as is by just copying it. |
An English sentence looks wrong. | Write a comment or issue via the Transifex interface. |
There is a correct English sentence or phrase. | Translate it.  |
(something else) | Write a comment or issue via the Transifex interface. |


**TODO**: The following table should be merged with the guidelines above.

If &hellip; | Then &hellip; | Example | Explanation
----------- | ------------- | --------| -----------
a text in double square brackets | Leave it as it is (for now) | [denial-of-service (DoS) attacks][DoS]
a text in angle brackets | Leave it as it is (for now) | \<a> | html code
\# (of different length)| Leave it as it is (for now) | Headline| Markdown format
2 asterisks followed by another 2 | copy them | \** something \** | mark as bold 
\n | copy it | this tracker.\nWhenever | new line character
Citations of emails or other | Copy it |  |
Code snippet | Copy it | \`echo hello\` |
Command | Copy it | `git clone https://github.com/QubesOS/qubes-secpack.git` |
Terminal output after a command | Copy it | `Cloning into 'qubes-secpack'...` |
Weird-words-with-hyphens | Copy it | devel-master-key-msg |
Keyboard Shortcut | Copy it | (Ctrl+O \<Enter> Ctrl+X) |
special characters | Copy them | Download &amp; Install |
caps | translate with caps | THIS IS A SCREAMING TEXT |
Technical abbreviations | Leave as is | PCI

#### Files that need special attention

* testt\_introduction_experts


#### Define language specific glossary


If &hellip; | Then &hellip; 
----------- | -------------
Domain      | Domäne in German



### General Translation Terminology Conventions
In general leave technical abbreviations as used.

If &hellip; | Then &hellip; 
------ | -------- 
Xen | Xen 
Qubes | Qubes
Qubes OS| Qubes OS
Qube | Qube
VM | VM 
TemplateVM | TemplateVM
ProxyVM| ProxyVM
AppVM | AppVM
DisposableVM | DisposableVM
CPU | CPU
dom0 | dom0
domU | domU
HCL | HCL
HVM | HVM
ServiceVM | ServiceVM
SystemVM | SystemVM
PVHVM | PVHVM
PV | PV
HVM | HVM
QWT | QWT
Qt | Qt
GTK | GTK


When in doubt please consult the Qubes [glossary]. 



### List of language-specific prefixes ###


Follow the [ISO-639 list of languages][standard-language-codes]. **TODO**: Where? When?


## Translation Priority List

The following pages of the Qubes OS website have the highest translation priority:
- https://www.qubes-os.org/intro/ **TODO**: Transifex link
- https://www.qubes-os.org/downloads/ **TODO**: Transifex link
- https://www.qubes-os.org/doc/templates/ **TODO**: Transifex link
- https://www.qubes-os.org/doc/system-requirements/ **TODO**: Transifex link
- https://www.qubes-os.org/getting-started/ **TODO**: Transifex link
- https://www.qubes-os.org/support/ **TODO**: Transifex link
- https://www.qubes-os.org/faq/ **TODO**: Transifex link
- https://www.qubes-os.org/doc/contributing/ **TODO**: Transifex link
- https://www.qubes-os.org/doc/doc-guidelines/ **TODO**: Transifex link
- https://www.qubes-os.org/doc/glossary/ **TODO**: Transifex link

This list may (and likely) will change in the future.


Transifex hints and tips
------------------------

 * Only reviewed (translated strings marked as reviewed in Transifex) will be used as translations
 * For convenience and efficiency you can use the automatic translation by Transifex - automatic translation almost always requires some polishing, but it can significantly speed up the translation process
 * any untranslated or unreviewed strings will be shown in English in the translated version, thus for a document to be marked successfully as translated, at least 80% of the content should translated _and_ marked as reviewed (**TODO**: ... before what?)
 * Make use of the Translation Memory feature where possible in order to save time. (But if you find an incorrect translation used repeatedly, try to fix it in those places - it will be removed from Translation Memory automatically once it can no longer be found in the translated text) **TODO** To be verified.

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

 * Vote on translations:
 **TODO**

 * notranslate tag explanation:
 **TODO**



Contact
-------

1. If there is a problem on how to translate a specific string then open an issue on that specific string via the Transifex Editor.
2. If there is a general issue on Transifex then compose a message there to the project leaders: (**TODO** list of account names)
3. In all other cases, contact us by writing to the [`qubes-translation` mailing list][support].



FAQ
---

### Should legal notices be translated?
No

### How to report an issue with translating content?
Write an email to the qubes-users [mailing list][qubes-users] and/or create an issue in [qubes-translated] repo and mark it with the label 'translation'. **TODO**: See the Contact section above.

### Can I organize a localization sprint?
Of course! Write an email to the [`qubes-translation` mailing list][support] and when all is set to the [`qubes-users` mailing list][qubes-users]. **TODO**: Why to `qubes-users`?


Questions, problems and improvements
------------------------------------

* If you have a question about something regarding the translation, please send it to the [`qubes-translation` mailing list][support].
* If you see that something in the translation documentation or the process itself should be fixed or improved, please [contribute] the change yourself or write to the [`qubes-translation` mailing list][support].
* To report an issue with the documentation, please follow our standard [issue reporting guidelines][issue].
  (If you report an issue with the documentation then you will likely be asked to address it unless there is a clear indication in your report that you are not willing or able to do so.)
* When you encounter problems, please create Transifex issues/comments or GitHub issues in the appropriate repository (for example, if documentation is unclear, the documentation repository is the correct one)



[glossary]: https://www.qubes-os.org/doc/glossary/
[Code of Conduct]: https://www.qubes-os.org/code-of-conduct/
[issue]: https://www.qubes-os.org/doc/reporting-bugs/
[contribute]: https://www.qubes-os.org/doc/contributing/
[support]: https://www.qubes-os.org/support/#qubes-translation
[version-example]: /doc/template/fedora/upgrade-25-to-26/
[standard-language-codes]: https://www.loc.gov/standards/iso639-2/php/code_list.php
[Transifex]: https://www.transifex.com/
[Transifex account]: https://www.transifex.com/signup/
[Transifex Translators]: https://docs.transifex.com/getting-started/translators
[Transifex Reviewers]: https://docs.transifex.com/translation/reviewing-strings
[original proposal]: https://github.com/tokideveloper/qubes-doc/blob/translation-workflow/basics_user/translation-workflow.md
[tokideveloper]: https://github.com/tokideveloper 
[Translation Priority List]: #translation-priority-list
[Translation Guidelines]:https://github.com/maiska/qubes-translation-orga/wiki/Translation-Guidelines
[documentation index page]: https://www.qubes-os.org/doc/
[Qubes mailing list]: https://www.qubes-os.org/support/
[Qubes translation mailing list]: https://groups.google.com/forum/#!forum/qubes-translation
[daringfireball Markdown]: https://daringfireball.net/projects/markdown/
[daringfireball backslash]: https://daringfireball.net/projects/markdown/syntax#backslash
[github Markdown]:https://guides.github.com/features/mastering-markdown/
[qubes-translated]: https://github.com/QubesOS/qubes-translated
[qubes-issues]: https://github.com/QubesOS/qubes-issues
[qubes-users]: https://www.qubes-os.org/support/#qubes-users
