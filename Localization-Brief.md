# Localization Brief

**About:** This is a localization brief concerning localizing the [Qubes OS *website*](https://www.qubes-os.org/), not the Qubes OS software.

**Target group:** The people reading the translations are (mostly security-aware) Qubes OS users and people interested in Qubes OS.

**Precision of translation:** Qubes OS is an operating system that focuses on security. In order to achieve that goal, the user may have to follow certain instructions on the website precisely. Therefore, it is important that the translations are as accurate as the sources. If you are unsure how something is meant then don't hesitate to ask the localization team (TODO: links or something).

**File formats:** The files to translate are essentially Markdown files which use the [Markdown syntax](https://en.wikipedia.org/wiki/Markdown). You should be familiar with the Markdown syntax. See e.g. [here](https://www.markdownguide.org/basic-syntax) for the basics and also see our [translation guidelines](https://github.com/maiska/qubes-translation-orga/wiki/Translation-Guidelines). Furthermore, the Markdown files are preceded by a [YAML front matter](https://jekyllrb.com/docs/front-matter/) which contains key-value pairs. Some of the values of these pairs are to translate (exactly: `title`) while the others are not.

**Mode and style**: Address politely and formally.

**Context:** In order to find the web page that relates to the Markdown file you are currently translating, do the following steps:

1. Go through the list of strings on the left side, beginning at the top, and keep an eye on the `Key` field at the bottom of the middle column.
2. If the `Key` field shows `permalink` then you are on the right string.
3. Copy the source value of that string (for example: `/doc/contributing`) to your clipboard.
4. In your web browser, open a new tab, type `https://www.qubes-os.org` into the address bar and paste the content of your clipboard. Now, the address bar should show the URL of the web page we are looking for (in the example: `https://www.qubes-os.org/doc/contributing`).
5. Hit the Enter key. You should now see the web page of the Markdown file you are currently translating.

**Delivery date:** There is no delivery date. Translate whenever you can.

**Client approval process:** After translation and reviewing, the translated strings will be pushed online on an irregular basis.

**Mistakes in source files:** One convention rule the website writers shall obey is that each sentence should be written in exactly one line – which results in exactly one sentence per string in the Transifex translation interface. However, sometimes this rule has been broken. If you see such examples then do NOT translate that string. Inform the localization team instead about this finding. Exceptions are code blocks.
