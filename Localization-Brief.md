# Localization Brief

**About:** This is a localization brief concerning localizing the [Qubes OS *website*](https://www.qubes-os.org/), not the Qubes OS software.

**Target group:** The people reading the translations are (mostly security-aware) Qubes OS users and people interested in Qubes OS.

**Precision of translation:** Qubes OS is an operating system that focuses on security. In order to achieve that goal, the user may have to follow certain instructions on the website precisely. Therefore, it is important that the translations are as accurate as the sources. If you are unsure how something is meant then don't hesitate to ask the localization team (TODO: links or something).

**File formats:** The files to translate are essentially Markdown files which use the [Markdown syntax](https://en.wikipedia.org/wiki/Markdown). You should be familiar with the Markdown syntax. See e.g. [here](https://www.markdownguide.org/basic-syntax) for the basics and also see our [translation guidelines](https://github.com/maiska/qubes-translation-orga/wiki/Translation-Guidelines). Furthermore, the Markdown files are preceded by a [YAML front matter](https://jekyllrb.com/docs/front-matter/) which contains key-value pairs. Some of the values of these pairs are to translate (exactly: `title`) while the others are not.

**Mode and style**: Address politely and formally.

**Context:** Look at the web page that is based on the Markdown file your are currently translating. You can construct the URL of that web page by appending the `permalink` value in the YAML front matter to `https://www.qubes-os.org`. E.g. if the `permalink` value is `/doc/contributing/` then the resulting URL is `https://www.qubes-os.org/doc/contributing/`.

**Delivery date:** There is no delivery date. Translate whenever you can.

**Client approval process:** After translation and reviewing, the translated strings will be pushed online on an irregular basis.

**Mistakes in source files:** One convention rule the website writers shall obey is that each sentence should be written in exactly one line – which results in exactly one sentence per string in the Transifex translation interface. However, sometimes this rule has been broken. If you see such examples then do NOT translate that string. Inform the localization team instead about this finding. Exceptions are code blocks.
