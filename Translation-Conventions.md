### Translation Conventions ###
This is based on the [original proposal](https://github.com/tokideveloper/qubes-doc/blob/translation-workflow/basics_user/translation-workflow.md) by [tokideveloper](https://github.com/tokideveloper).

Please pay attention to the following conventions when translating the website of Qubes OS:

1.  Keep in mind that this list here may be updated in the future.
    So, you may have a look at it from time to time.
2.  Check the [priority list](https://github.com/maiska/qubes-translation-orga/wiki/Translation-Priority-List) to see which resources are the most important to translate.
3.  Prioritize translating upper strings over lower ones.
4.  Look at the web page of the file you are going to translate.
5.  On the [documentation index page](https://www.qubes-os.org/doc/):
    - Only translate an item of the doc index if and only if the related page has been translated fully or almost fully.
    - Translate both the index item and the related page title the same way if they are equal.
4.  Currently, pictures are not to be translated.
    In order to help understanding the words in these pictures, place those words into braces after their translations like this:
    ... an application VM (AppVM) connects to a firewall VM (FirewallVM)...
5.  Try to translate a whole paragraph at once - it makes paragraphs more coherent and readable.
5.  Make use of the Translation Memory feature where possible in order to save time.
6.  The translations will go live as soon as possible (in most cases in an automated way, but corner cases may happen) after a successful review.
    You may have a look at the result in corner cases.
7.  Keep in mind that our files are very technical and often use a lot of technical jargon. It is best to read the whole file before starting a translation to make sure you understand its meaning. If you are not sure what a specific phrase in the English version means then feel encouraged to ask the [Qubes mailing list](https://www.qubes-os.org/support/) or the [Qubes translation mailing list](https://groups.google.com/forum/#!forum/qubes-translation).
8.  Do not translate any code in code blocks - only comments should be translated. If in doubt which part of the code block is a comment, consult the mailing list.
9.  Do NOT touch any weblinks or file paths.
    Leave them as-is.
10.  Keep in mind that the documentation uses **Markdown** files as source files to translate.
    Thus, any character string with special Markdown meaning has to be kept untranslated or to be adapted if necessary.
    See [here][daringfireball Markdown] and [here][github Markdown] for general manuals how to write in Markdown.
    Also see our [Markdown Conventions] followed in this documentation.
    Markdown is a fairly simple language, so often it will be enough just to leave any special characters like asterisks or square brackets in place.
11.  Do not split a single translation sentence over multiple lines. (This should not be possible when using the Transifex interface.)
12.  If a source sentence is split over several lines then comment on it or open a new issue via the Transifex interface.
13.  If there are multiple source sentences in a single line then comment on it or open a new issue via the Transifex interface.
14.  Translate a file line-by-line with respect to the context.
    Do not translate random lines without regarding the context.
15.  Use formal language.
16.  Don't forget final periods etc. if given in the source phrase (unless it would be contrary to your language's punctuation rules).
17.  Pay attention to the differences between diacritics, apostrophes, quotation marks, backticks and so on, especially in code.
18.  Know the "false friends" of your language.
19. Follow language-dependent guidelines you should work out in advance and write them down on a new page here.
    (E.g. in German, a typical question is about which quotation marks to use: either `„“` or `»«`.)
    Those guidelines should be specified in advance and written down on this page in the following lines in the *translated* versions of the page.
20.  Follow the guidelines given in the following table.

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
