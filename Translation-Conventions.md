### Translation Conventions ###
This is based on the [original proposal](https://github.com/tokideveloper/qubes-doc/blob/translation-workflow/basics_user/translation-workflow.md) by [tokideveloper](https://github.com/tokideveloper).

Please pay attention to the following conventions when translating the website of Qubes OS:

1.  Keep in mind that this list here may be updated in the future.
    So, you may have a look at it from time to time.
2.  Prioritize translating the following resources over other resources (**TODO** Establish a process for updating the list regularily. **TODO** Make a complete list and put it to a separate page.):
    - https://www.qubes-os.org/intro/
    - https://www.qubes-os.org/downloads/
    - https://www.qubes-os.org/doc/templates/
    - https://www.qubes-os.org/doc/system-requirements/
    - https://www.qubes-os.org/getting-started/
    - https://www.qubes-os.org/support/
    - https://www.qubes-os.org/faq/
    - https://www.qubes-os.org/doc/contributing/
    - https://www.qubes-os.org/doc/doc-guidelines/
    - https://www.qubes-os.org/doc/glossary/
    - page(s) concerning the translation workflow, translation guidelines etc. **TODO**
2.  Prioritize translating upper strings over lower ones.
3.  Look at the web page of the file you are going to translate.
    You can find the URL of the corresponding web page here: **TODO**
3.  On the [documentation index page](https://www.qubes-os.org/doc/):
    - Only translate an item of the doc index if and only if the related page has been translated fully or almost fully.
    - Translate both the index item and the related page title the same way if they are equal.
4.  Currently, pictures are not to be translated.
    In order to help understanding the words in these pictures, place those words into braces after their translations.
    Example: **TODO**
5.  Try to translate a whole paragraph at once.
    This way a user can understand the whole matter of that paragraph better.
5.  Make use of the Translation Memory feature where possible in order to save time. (Drawback: Bad translations would be repeated again and again, too.)
6.  The translations will go life every (hour/day? **TODO**) after a successful review.
    You may have a look at the result in corner cases.
7.  If you are not sure what a specific phrase in the English version means then feel encouraged to ask the trusted people via **TODO** or the Qubes OS team via **TODO**.
8.  When translating code blocks then translate carefully since some words are not to be translated.
    Also keep a special way of how to write the translated phrases.
    Copying to your favorite text editor and copying back to Transifex could help.
9.  Do NOT touch any weblinks or file paths.
    Leave them as-is.
10.  Keep in mind that the documentation uses **Markdown** files as source files to translate.
    Thus, any character string with special Markdown meaning has to be kept untranslated or to be adapted if necessary.
    See [here][daringfireball Markdown] and [here][github Markdown] for general manuals how to write in Markdown.
    Also see our [Markdown Conventions] followed in this documentation.
11.  We try to have reviewers and trusted people for each target language.
    You may ask them for help.
    Here is the current list: *TODO*
    Or: You may find them **WHERE? TODO!**
12.  Keep in mind that our files are of very technical content.
    You should understand the general content of a file before translating it.
    If you need help then feel free to contact the trusted people of your target language via **TODO** or contact the Qubes OS team via **TODO**.
13.  Do not split a single translation sentence over multiple lines. (This should not be possible when using the Transifex interface.)
14.  If a source sentence is split over several lines then comment it or open a new issue via the Transifex interface.
    You can do this by commenting that phrase or opening a new issue using the Transifex interface in both cases.
15.  If there are multiple source sentences in a single line then comment it or open a new issue via the Transifex interface.
16.  Translate a file line-by-line with respect to the context.
    Do not translate random lines without regarding the context.
17.  Address formally.
18.  Don't forget final periods etc. if given in the source phrase.
19.  Pay attention to the differences between diacritics, apostrophes, quotation marks, backticks and so on.
20.  Know the "false friends" of your language.
21.  As Andrew David Wong mentioned in a Transifex comment:
     > Comma placement relative to quotation marks is determined by regional convention. See, e.g.,
     > http://blog.apastyle.org/apastyle/2011/08/punctuating-around-quotation-marks.html
     > https://owl.english.purdue.edu/owl/resource/577/03/
     > http://www.quickanddirtytips.com/education/grammar/how-to-use-quotation-marks
     > (Edited to add: The above remark applies to English.)"
22. Follow language-dependent guidelines you should work out in advance and write them down on a new page here.
    (E.g. in German, a typical question is about which quotation marks to use: either `„“` or `»«`.)
    Those guidelines should be specified in advance and written down on this page in the following lines in the *translated* versions of the page.
23.  Follow the guidelines given in the following table.

| Type | Source string | Translated string (e.g. German (de))| Note |
| ---- | ------------- | ----------------------------------- | ---- |
| **an internal server path** | /doc/path/to/some/file | **/de**/doc/path/to/some/file | Adapt the prefix with regard to the target language (see the list below). |
| **an external URL** | http://somewhere.on.the.internet/some/path/ | http://somewhere.on.the.internet/some/path/ | Keep it as is. |
| **a local path** | /etc/passwd | /etc/passwd | Keep it as is. |
| **a command** | cp /etc/passwd . | cp /etc/passwd . | Keep it as is. |
| **a file excerpt** | # This is an example of<br># how to use the command<br># echo in order to print<br># "Hello!" and $hello.<br><br>echo "Hello!" $hello | **# Dies ist ein Beispiel,**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#[This is an example of]<br>**# wie man den Befehl echo**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#[how to use the command]<br>**# verwendet, um "Hello!"**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#[echo in order to print]<br>**# und $hello auszugeben.**&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;#["Hello!" and $hello.]<br><br>echo "Hello!" $hello | Keep commands as is. Translate comment lines by keeping the comment markers, writing the translated comment line first and appending the *un*translated comment line whereas the untranslated comment line is to be written in square brackets `[]` and there are at least five space characters between the translated comment line and the untranslated one. Do not translate identifiers and proper names. |
| **YAML header** | \-\-\-<br>layout: doc<br>title: VM Tools<br>permalink: /doc/vm-tools/<br>redirect_from:<br>- /en/doc/vm-tools/<br>- /doc/VmTools/<br>- /wiki/VmTools/<br>\-\-\- | \-\-\-<br>layout: doc<br>title: **VM-Werkzeuge**<br>permalink: **/de**/doc/vm-tools/<br>redirect_from:<br>- <br>- **/de**/doc/VmTools/<br>- **/de**/wiki/VmTools/<br>\-\-\- | Remove the /en/&hellip; path as given in the example.|
| **inline-style link**<br>*(no space between *`](`*)* | \[An internal file\](/doc/internal/link/to/file/) | \[**Eine interne Datei**\](**/de**/doc/internal/link/to/file/) | |
| **inline-style link with title**<br>*(no space between *`](`*, but a space after the URL and before *`"`*)* | \[An internal file\](/doc/internal/link/to/file/ "Click here to get to the internal file!") | \[**Eine interne Datei**\](**/de**/doc/internal/link/to/file/ "**Klicken Sie hier, um zur internen Datei zu gelangen!**") | |
| **reference-style link**<br>*(no space between *`][`* and between *`]:`*)* | \[An internal file\]\[any non-visible reference text\]<br>&hellip;<br>\[any non-visible reference text\]: /doc/internal/link/to/file/ | \[**Eine interne Datei**\]\[any non-visible reference text\]<br>&hellip;<br>\[any non-visible reference text\]: **/de**/doc/internal/link/to/file/ | |
| **reference-style link without special link text** | \[An internal file\]<br>&hellip;<br>\[An internal file]: /doc/internal/link/to/file/ | \[**Eine interne Datei**\]<br>&hellip;<br>\[**Eine interne Datei**\]: **/de**/doc/internal/link/to/file/ | |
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

&hellip;, /de (German), &hellip;, /en or no prefix (American English), &hellip;, /fr (French), &hellip; (to be completed)