Website Translation Guidelines 
==============================

Overview
--------

**About**:
This page concerns localizing the [Qubes OS *website*](https://www.qubes-os.org/), not the Qubes OS software.

**Platform**:
We use [Transifex] to work on Qubes translations.
You can make an account there to contribute to a variety of open source projects looking for translations - including us. :)

**Target group**:
The people reading the translations are (mostly security-aware) Qubes OS users and people interested in Qubes OS.

**Precision of translation**:
Qubes OS is an operating system that focuses on security.
In order to achieve that goal, the user may have to follow certain instructions on the website precisely.
Therefore, it is important that the translations are as accurate as the sources.
If you are unsure how something is meant then don't hesitate to ask the localization team.
See the [Contact section](#contact) below.

**File formats**:
The files to translate are essentially [Markdown files](https://en.wikipedia.org/wiki/Markdown) and [YAML files](https://en.wikipedia.org/wiki/YAML).

**Mode and style**:
Address politely and formally.

**Delivery date**:
There is no delivery date. Translate whenever you can.

**Client approval process**:
After translation and reviewing, the translated strings will be pushed online on an irregular basis.

**Mistakes in source files**:
Open an issue via the Transifex Editor on that particular string that seems to be incorrect.



Requirements
------------

To be able to translate the Qubes OS website documentation in a specific language, there should be at least two volunteers for this language already ready to contribute: one translator and one reviewer.
A person can have only one role at a time for a language.
Several people can be assigned to different teams.
But both reviewers and translators can be coordinators/maintainers/responsible for a certain language.
**Note**: Translator and Reviewer for a given language and string should not be the same person.

### Translator

A [Transifex translator][Transifex Translators]

* needs a [Transifex account],
* translates the files using the Transifex interface and following the guidelines on this page.

### Reviewer

A [Transifex reviewer][Transifex Reviewers]

* needs a [Transifex account],
* corrects translations if necessary,
* does not review own translations,
* considers all [Translation Guidelines] *carefully*.




How to start
------------

* Make a [Transifex] account.
* Subscribe to the [`qubes-translation` mailing list][support] and preferably also to the [`qubes-users` mailing list][qubes-users]. **TODO**: Why qubes-users?
* Write an email to the [`qubes-translation` mailing list][support], briefly introducing yourself and the the desired role and language(s) to be translated and the name of your Transifex account. **TODO**: Isn't this a step already in Transifex?
* Somebody will assign you to the group and you will receive an email (we will do it as fast as possible, but it's a manual process, so it may take a day or so - in the meantime, you can read the resources below).
* Read this guide.
* Read the [Code of Conduct].
* If you are the first to work on a language, please start working on the language specific glossary. (**TODO**: The language-specific glossary is just the translated glossary, isn't it?)
  For this purpose please familiarize yourself with the terms defined in the [glossary].



Translation Guidelines
----------------------

This list is based on the [original proposal] by [tokideveloper]. **TODO** Delete this sentence?

Please pay attention to the following guidelines when translating the website of Qubes OS:

1.  Keep in mind that this list here may be updated in the future.
    So, you may have a look at it from time to time.
2.  Check the [Translation Priority List] to see which resources are the most important to translate.
3.  Prioritize translating upper strings over lower ones.
    Translate fully rather than partially.
4.  Have a look at the web page of the file you are going to translate.
    See below in the section of the appropriate file type.
5.  Currently, pictures are not to be translated.
    In order to help understanding the words in these pictures, place those words into brackets after their translations.
    For example, translate
    ```
    Click on "Copy".
    ```
    into this (e.g. German):
    ```
    Klicken Sie auf „Kopieren“ („Copy“).
    ```
6.  Try to translate a whole paragraph at once - it makes paragraphs more coherent and readable.
7.  Make use of the Translation Memory feature (see the suggestions on the right side of the Transifex Editor) where possible in order to save time.
8.  The translations will go live as soon as possible (in most cases in an automated way, but corner cases may happen) after a successful review.
    You may have a look at the result in corner cases.
9.  Keep in mind that our files are very technical and often use a lot of technical jargon.
    It is best to read the whole file before starting a translation to make sure you understand its meaning.
    If you are not sure what a specific phrase in the English version means then feel encouraged to ask the [`qubes-users` mailing list][qubes-users] or the [`qubes-translation` mailing list][support].
10. Keep in mind that the Qubes OS documentation uses **Markdown** files and **YAML** files as source files to translate.
    Thus, any character string with special Markdown (resp. YAML) meaning has to be kept untranslated or to be adapted if necessary.
    Also see our Markdown/YAML Translation Guidelines below.
11. Use a formal and polite language.
12. Do not split a single translation sentence over multiple lines.
13. If a source sentence is split over several lines then comment on it or open a new issue via the Transifex Editor.
    Exceptions are code blocks.
14. If there are multiple source sentences in a single line then comment on it or open a new issue via the Transifex Editor.
    Exceptions are code blocks and YAML files.
15. Translate a file line-by-line with respect to the context.
    Do not translate random lines without regarding the context.
16. Do not forget final periods etc. if given in the source phrase (unless it would be contrary to your language's punctuation rules).
17. Pay attention to the differences between diacritics, apostrophes, quotation marks, backticks and so on, especially in code.
18. Know the "false friends" of your language.
19. You may use machine translation carefully as a base to speed up work.




### Markdown Translation Guidelines

You should be familiar with the Markdown syntax.
Markdown is a fairly simple language, so often it will be enough just to leave any special characters like asterisks or square brackets in place.
See e.g. [here](https://www.markdownguide.org/basic-syntax), [daringfireball Markdown] and [GitHub Markdown] for the basics.
Follow the following rules.

#### Context

In order to find the web page that relates to the Markdown file you are currently translating, do the following steps:

1. Go through the list of strings on the left side, beginning at the top, and keep an eye on the `Key` field at the bottom of the middle column.
2. If the `Key` field shows `permalink` then you are on the right string.
3. Copy the source value of that string (for example: `/doc/contributing`) to your clipboard.
4. In your web browser, open a new tab, enter `https://www.qubes-os.org` into the address bar and paste the content of your clipboard.
   Now, the address bar should show the URL of the web page we are looking for (in the example: `https://www.qubes-os.org/doc/contributing`).
5. Hit the Enter key.
   You should now see the web page of the Markdown file you are currently translating.

#### Newline Characters

If you see newline characters (looks like an arrow like `↵`) in the Transifex Editor then copy them.
**Do not delete or insert any newline characters!**

For example, translate
```
This is the first line.↵This is the second line.
```
into this (e.g. German):
```
Dies ist die erste Zeile.↵Dies ist die zweite Zeile.
```

Hint: Throughout the other guide examples, we will show a newline rather than a newline character.

#### YAML Front Matter

At the beginning of a Markdown file, there is a [YAML front matter](https://jekyllrb.com/docs/front-matter/).
Only translate the title of it and copy the rest.

For example, translate
```
---
layout: doc
title: VM Tools
permalink: /doc/vm-tools/
redirect_from:
- /en/doc/vm-tools/
- /doc/VmTools/
- /wiki/VmTools/
---
```
into this (e.g. German):
```
---
layout: doc
title: VM-Werkzeuge
permalink: /doc/vm-tools/
redirect_from:
- /en/doc/vm-tools/
- /doc/VmTools/
- /wiki/VmTools/
---
```

#### Underlined Headings

The number of `=` and `-` characters for underlining (sub)sections shall match the number of characters in that (sub)section title and must be at least 3.
Translate the heading.

For example, translate
```
Section Title
=============
```
into this (e.g. German):
```
Abschnittstitel
===============
```

#### ATX-Style Headings

Copy the number of `#` characters in front of the heading and translate the heading.

For example, translate
```
### Subsubsection Title
```
into this (e.g. German):
```
### Unterunterabschnittstitel
```

#### URLs and Paths in Links

Translate them by just copying them.
Do not add a space between `](`.
If there is a title in `""` then translate it.

For example, translate
```
[This](/doc/example) is an example for an internal path.

And [this](https://en.wikipedia.org/ "To the Wikipedia") is an example for an external URL with title.
```
into this (e.g. German):
```
[Dies](/doc/example) ist ein Beispiel für einen internen Pfad.

Und [dies](https://en.wikipedia.org/ "Zur Wikipedia") ist ein Beispiel für eine externe URL mit Titel.
```

#### File excerpts

Within the file excerpts,

* Keep commands as is.
* Do not translate identifiers nor proper names.
* Translate comment lines by keeping the comment markers, writing the translated comment line first and appending the untranslated comment line whereas the untranslated comment line is to be written in square brackets `[]` and there are at least five space characters between the translated comment line and the untranslated one.

For example, translate
~~~
```sh
# This is an example of
# how to use the command
# echo in order to print
# "Hello!" and $hello.

echo "Hello!" $hello
```
~~~
into this (e.g. German):
~~~
```sh
# Dies ist ein Beispiel,      #[This is an example of]
# wie man den Befehl echo     #[how to use the command]
# verwendet, um "Hello!"      #[echo in order to print]
# und $hello auszugeben.      #["Hello!" and $hello.]

echo "Hello!" $hello
```
~~~

If in doubt which part of the code block is a comment, open a new issue on Transifex.

#### Other code blocks

Translate them by just copying them.

For example, translate
~~~
```shell_session
$ echo hello
hello
```
~~~
into this (e.g. German):
~~~
```shell_session
$ echo hello
hello
```
~~~

#### Code Snippets

Just copy them.

For example, translate
```
Enter `echo hello` into the terminal.
```
into this (e.g. German):
```
Geben Sie `echo hello` ins Terminal ein.
```

#### HTML Tags

Just copy [HTML](https://en.wikipedia.org/wiki/HTML) tags.

For example, translate
```
<a href="https://en.wikipedia.org/">The English Wikipedia</a> knows a lot.
```
into this (e.g. German):
```
<a href="https://en.wikipedia.org/">Die englische Wikipedia</a> weiß eine Menge.
```

#### Quotes

Translate quotes and append `(translation)` (with "translation" being translated) to the quote in order to mark it as a translated one.

For example, translate
```
This is a quote example.
```
into this (e.g. German where "Übersetzung" means "translation"):
```
Dies ist ein Zitatbeispiel. (Übersetzung)
```

#### Escape Sequences

Just copy them.
There are [Markdown escape sequences](https://daringfireball.net/projects/markdown/syntax#backslash) and [HTML escape sequences](https://en.wikipedia.org/wiki/HTML#Character_and_entity_references), and others.

For example, translate
```
This is a single asterisk: \*
This is a single backslash: \\
This is a single underscore: \_
This is a single newline: \n
This is a single HTML ampersand: &amp;
```
into this (e.g. German):
```
Dies ist ein einzelner Asterisk: \*
Dies ist ein einzelner Backslash: \\
Dies ist ein einzelner Unterstrich: \_
Dies ist ein einzelner Zeilenumbruch: \n
Dies ist ein einzelnes HTML-Kaufmannsund: &amp;
```

#### Button Labels etc.

Put the original label in brackets after its translation.
This way, it doesn't matter if the software has been translated or not since both cases are considered.

For example, translate
```
Click on "Copy".
```
into this (e.g. German):
```
Klicken Sie auf „Kopieren“ („Copy“).
```

#### Keyboard Shortcuts

Translate only keys like `Ctrl`, `Shift`, `Alt` etc. and copy the rest.

For example, translate
```
Press Ctrl+Shift+C.
```
into this (e.g. German):
```
Drücken Sie Strg+Umschalt+C.
```

#### Screenshots

Keep it as is.

For example, translate
```
![edit-button-desktop](/attachment/wiki/doc-edit/03-button2.png)
```
into this (e.g. German):
```
![edit-button-desktop](/attachment/wiki/doc-edit/03-button2.png)
```

#### Glossary Terms

##### Glossary Terms in Texts

Do not translate terms from the [Qubes OS glossary](https://www.qubes-os.org/doc/glossary/) but copy them.
In general, leave technical abbreviations as used.

##### Glossary Terms Descriptions

*This translation guideline only applies to the [Qubes OS glossary page](https://www.qubes-os.org/doc/glossary/).*

Append a literal translation after its first use (or its first writing out in full) in brackets.

For example, translate the beginning of the [`domU` entry](https://www.qubes-os.org/doc/glossary/#domu)
```
Unprivileged Domain.
Also known as guest domains, domUs are the counterparts to dom0.
```
into this (e.g. German where "wörtlich" means "literally"):
```
Unprivileged Domain (wörtlich „Unprivilegierte Domäne“).
Auch bekannt als Gast-Domänen, domUs sind die Gegenstücke zu dom0.
```



### HTML Translation Guidelines

#### HTML Tags

Do not translate [HTML](https://en.wikipedia.org/wiki/HTML) tags but copy them.

For example, translate
```
<a href="https://en.wikipedia.org/">The English Wikipedia</a> knows a lot.
```
into this (e.g. German):
```
<a href="https://en.wikipedia.org/">Die englische Wikipedia</a> weiß eine Menge.
```


#### HTML Escape Sequences

Just copy them.

For example, translate
```
This is a single HTML ampersand: &amp;
```
into this (e.g. German):
```
Dies ist ein einzelnes HTML-Kaufmannsund: &amp;
```



### YAML Translation Guidelines

The [YAML](https://en.wikipedia.org/wiki/YAML) files to translate contain essentially key-value pairs of the format `key: value`.
Only the values are to be translated.
In the Transifex editor, only the values appear and only the values can be translated.
However, some values are tagged as "locked" (like those of key `url` and `icon`) which means that you cannot translate them manually and that they are translated automatically by copying the source value.
So, you only have to translate the translatable values.


#### Context

Find the context of the text snippets in the YAML files here:

* The file [`data_architecture.yml`](https://github.com/QubesOS/qubesos.github.io/blob/master/_data/architecture.yml) (**TODO**: Add Transifex link) contains the lists of links in the footer of each page on [the Qubes OS website](https://www.qubes-os.org/).
* The file [`data_download.yml`](https://github.com/QubesOS/qubesos.github.io/blob/master/_data/download.yml) (**TODO**: Add Transifex link) contains the text snippets of the [downloads page](https://www.qubes-os.org/downloads/).
* The file [`data_experts.yml`](https://github.com/QubesOS/qubesos.github.io/blob/master/_data/experts.yml) (**TODO**: Add Transifex link) contains the text snippets of the [experts page](https://www.qubes-os.org/experts/).
* The file [`data_hcl.yml`](https://github.com/QubesOS/qubesos.github.io/blob/master/_data/hcl.yml) (**TODO**: Add Transifex link) contains the text snippets of the [HCL page](https://www.qubes-os.org/experts/).
* The file [`data_includes.yml`](https://github.com/QubesOS/qubesos.github.io/blob/master/_data/includes.yml) (**TODO**: Add Transifex link) contains
  * the labels of the widgets on the left side of every [documentation page](https://www.qubes-os.org/doc/),
  * the labels of the widgets on the [Introduction page](https://www.qubes-os.org/intro/)**???** (**TODO**: This seems to be outdated since it's used in `_includes/intro.html` but there is no `{% include intro.html %}` or such anywhere. So, maybe it can be removed?) ,
  * the labels of the widgets and the title on the [News page](https://www.qubes-os.org/news/),
  * the texts of some banners:
    * a warning of third-party documentation,
    * a warning of translated documentation,
  * the table of contents heading ("Contents") on every [documentation page](https://www.qubes-os.org/doc/),
  * some snippets related to news on the [Home page](https://www.qubes-os.org/),
  * some snippets of the footer:
    * the copyright holder mentioned in the footer of each page on [the Qubes OS website](https://www.qubes-os.org/),
    * the labels of the search bar in the footer of each page on [the Qubes OS website](https://www.qubes-os.org/),
    * the links below the copyright note in the footer of each page on [the Qubes OS website](https://www.qubes-os.org/),
  * snippets on the [News by Category page](https://www.qubes-os.org/news/categories/),
  * then
    * the "Download" widget on the [News page](https://www.qubes-os.org/news/),
    * some "News" and "News by Category" titles, (**TODO**: This seems to be unused. To be removed?)
  * snippets from [the XSA Tracker page](https://www.qubes-os.org/security/xsa/),
    * the [Statistics section](https://www.qubes-os.org/security/xsa/#statistics),
    * the [Tracker section](https://www.qubes-os.org/security/xsa/#tracker),
    * (**TODO**: There are some more strings in `_includes/xsa.html` untranslated. To be extracted to `data_includes.yml`.)
  * snippets from the [Security Bulletins page](https://www.qubes-os.org/security/bulletins/).
  * snippets from the [Canaries page](https://www.qubes-os.org/security/canaries/),
* The file [`data_index.yml`](https://github.com/QubesOS/qubesos.github.io/blob/master/_data/index.yml) (**TODO**: Add Transifex link) contains the [Documentation Index page](https://www.qubes-os.org/doc/).
  * Only translate an item of the doc index if and only if the related page has been translated fully or almost fully.
  * Translate both the index item and the related page title the same way if they are equal.
* The file [`data_research.yml`](https://github.com/QubesOS/qubesos.github.io/blob/master/_data/research.yml) (**TODO**: Add Transifex link) contains the [Research page](https://www.qubes-os.org/research/).
* The file [`data_style_guide_content.yml`](https://github.com/QubesOS/qubesos.github.io/blob/master/_data/style_guide_content.yml) (**TODO**: Add Transifex link) contains snippets from the [Style Guide page](https://www.qubes-os.org/doc/style-guide/).
* The file [`data_team.yml`](https://github.com/QubesOS/qubesos.github.io/blob/master/_data/team.yml) (**TODO**: Add Transifex link) contains the lists of the [Team page](https://www.qubes-os.org/team/).
* The file [`data_teamtexts.yml`](https://github.com/QubesOS/qubesos.github.io/blob/master/_data/teamtexts.yml) (**TODO**: Add Transifex link) contains the texts on the [Team page](https://www.qubes-os.org/team/).
* The file [`insomnia_data_catnews.yml`](???) (**TODO**: Add Transifex link) contains ??? **TODO**.
* The file [`insomnia_data_news.yml`](???) (**TODO**: Add Transifex link) contains ??? **TODO**.



### Rules of thumb for translators ###

If &hellip; | Then &hellip;
----------- | -------------
A single character or a string of characters that looks weird or neither like an English sentence  nor like an English phrase. | Do not translate it. Take it as is by just copying it.
An English sentence looks wrong. | Write a comment or issue via the Transifex interface.
There is a correct English sentence or phrase. | Translate it.
(something else) | Write a comment or issue via the Transifex interface.



## Translation Priority List

The following pages of the Qubes OS website have the highest translation priority:
- [this page](#) (**TODO**: Add Transifex link)
- [Glossary](https://www.qubes-os.org/doc/glossary/) (**TODO**: Add Transifex link)
- [the home page](https://www.qubes-os.org/) (**TODO**: Add Transifex link)
- [Introduction](https://www.qubes-os.org/intro/) (**TODO**: Add Transifex link)
- [System Requirements](https://www.qubes-os.org/doc/system-requirements/) (**TODO**: Add Transifex link)
- [Downloads](https://www.qubes-os.org/downloads/) (**TODO**: Add Transifex link)
- [Getting Started](https://www.qubes-os.org/getting-started/) (**TODO**: Add Transifex link)
- [Templates](https://www.qubes-os.org/doc/templates/) (**TODO**: Add Transifex link)
- [Support](https://www.qubes-os.org/support/) (**TODO**: Add Transifex link)
- [FAQ](https://www.qubes-os.org/faq/) (**TODO**: Add Transifex link)
- [Contributing](https://www.qubes-os.org/doc/contributing/) (**TODO**: Add Transifex link)
- [Documentation Guidelines](https://www.qubes-os.org/doc/doc-guidelines/) (**TODO**: Add Transifex link)
- all YAML files

This list may (and likely) will change in the future.
Once all pages in this list are translated into your language and reviewed, we will show your language in the language switcher on the top bar of the website.


Transifex hints and tips
------------------------

 * Only reviewed (translated strings marked as reviewed in Transifex) will be used as translations
 * For convenience and efficiency you can use the automatic translation by Transifex - automatic translation almost always requires some polishing, but it can significantly speed up the translation process
 * Make use of the Translation Memory feature where possible in order to save time.
   (But if you find an incorrect translation used repeatedly, try to fix it in those places - it will be removed from Translation Memory automatically once it can no longer be found in the translated text) **TODO** To be verified.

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



FAQ
---

### Should legal notices be translated?
No.

### How to report an issue with translating content?
Write an email to the [`qubes-users` mailing list][qubes-users] and/or create an issue in the [qubes-translated] repository and mark it with the label `translation`. **TODO**: See the [Contact](#contact) section. **TODO**: Add label `translation` to qubes-translation:Issues:Labels.

### Can I organize a localization sprint?
Of course! Write an email to the [`qubes-translation` mailing list][support] and when all is set to the [`qubes-users` mailing list][qubes-users]. **TODO**: Why to `qubes-users`? What does a localization sprint look like in general?



Questions, problems and improvements
------------------------------------

* If you see that something in the translation documentation or the process itself should be fixed or improved, please [contribute] the change yourself or write to the [`qubes-translation` mailing list][support].
  * To report an issue with the documentation, please follow our standard [issue reporting guidelines][issue].
    (If you report an issue with the documentation then you will likely be asked to address it unless there is a clear indication in your report that you are not willing or able to do so.)
* See the [Contact](#contact) section.



Contact
-------

1. If there is a problem on how to translate a specific string then open an issue on that specific string via the Transifex Editor.
2. If there is a general issue on Transifex then compose a message there to the project leaders of the Qubes OS team on Transifex: (**TODO** list of account names)
3. In all other cases, contact us by writing to the [`qubes-translation` mailing list][support].


Happy translating!


[glossary]: https://www.qubes-os.org/doc/glossary/
[Code of Conduct]: https://www.qubes-os.org/code-of-conduct/
[issue]: https://www.qubes-os.org/doc/reporting-bugs/
[contribute]: https://www.qubes-os.org/doc/contributing/
[support]: https://www.qubes-os.org/support/#qubes-translation
[standard-language-codes]: https://www.loc.gov/standards/iso639-2/php/code_list.php
[Transifex]: https://www.transifex.com/
[Transifex account]: https://www.transifex.com/signup/
[Transifex Translators]: https://docs.transifex.com/getting-started/translators
[Transifex Reviewers]: https://docs.transifex.com/translation/reviewing-strings
[original proposal]: https://github.com/tokideveloper/qubes-doc/blob/translation-workflow/basics_user/translation-workflow.md
[tokideveloper]: https://github.com/tokideveloper 
[Translation Priority List]: #translation-priority-list
[Translation Guidelines]: #translation-guidelines
[documentation index page]: https://www.qubes-os.org/doc/
[Qubes translation mailing list]: https://groups.google.com/forum/#!forum/qubes-translation
[daringfireball Markdown]: https://daringfireball.net/projects/markdown/
[github Markdown]:https://guides.github.com/features/mastering-markdown/
[qubes-translated]: https://github.com/QubesOS/qubes-translated
[qubes-issues]: https://github.com/QubesOS/qubes-issues
[qubes-users]: https://www.qubes-os.org/support/#qubes-users
