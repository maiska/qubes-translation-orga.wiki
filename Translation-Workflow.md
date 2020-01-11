## Guidelines: 
### Welcome message
Hello and thank you for your interest in translating for Qubes OS!

Our translation process is handled through [Transifex](https://www.transifex.com), a translation platform used by many open source projects.

If you want to join us as a translator or reviewer, make an account at Transifex (https://www.transifex.com/otf/qubes) and tell us at the [qubes-translation mailing list] your account name and language(s) you are interested in. If you would like to help in other roles (see below), tell us on the mailing list, too.

If there are any questions you don't know whom to ask then also write to the [qubes-translation mailing list][mailing list qubes-translation].

And please be patient - this guide is always a work in progress, and suggestions on improving it are always welcome!

### General workflow

1. Website maintainers and code maintainers update/upload untranslated strings to Transifex whenever they make changes (website) or a new version of a package is released (code)
2. Translators translate on Transifex, consulting the [Translation Guidelines](https://github.com/maiska/qubes-translation-orga/wiki/Translation-Guidelines), [Translation Conventions](https://github.com/maiska/qubes-translation-orga/wiki/Translation-Conventions) and [Translation Priority List](https://github.com/maiska/qubes-translation-orga/wiki/Translation-Priority-List).
3. Reviewers (important: a reviewer should never review their own translation!) review the translations, correct any problems and mark files as translated.
4. Translated files are automatically uploaded to the correct github repository via Transifex webhooks and GitHub API integration.

### Translation project roles


| Type | [Tasks] |
| ---- | ------------- |
| Controller |  <ul><li>be available for problems/questions/improvements of the workflow</li><li>maintain this wiki and workflow information</li><li>assign roles and projects in Transifex to translators and reviewers</li><li>perform periodic overview of currently translated/obsolete/uploaded etc. content</li></ul> currently performed by https://github.com/marmarta |
| Translator | <ul><li>a [Transifex role][Transifex Translators] needs [Transifex account] </li><li>[Translation Priority List] shows the file to translate first</li><li>translate the files  using the Transifex interface and follow the [Translation Conventions]</li><li>fully translate rather than partially</li><li>use machine translation as a base to speed up work</li></ul> |
| Reviewer | <ul><li>a [Transifex role][Transifex Reviewers] needs a [Transifex account]</li><li>correct translations if necessary</li><li>[Translation Priority List](#translation-priority-list) shows which file to review first</li><li>review fully translated files first</li><li>do not review own translations</li><li>consider all [Translation Conventions] *carefully*</li><li> **Translator** and **Reviewer** for a given language should not be the same person</li></ul> |
|Tester | <ul><li>check links if their names are correct (and the links work)</li><li>check the priority list [Translation Priority List] to decide which file to test first</li><li>check the translated files in the *Test branch* for correct formatting</li><li>move to or merge with the *Master branch* (i.e. getting online)</li><li>update the column `Tested` in the [Translation Priority List] </li><li>After all tests have succeeded, the tester uploads the file to the official online website. If a test fails, the tester has to comment the mistake or open an issue via the Transifex interface</li></ul>|


Footnotes:

* [1](https://github.com/QubesOS/qubes-issues/issues/2824#issuecomment-305075823)
* [2](https://github.com/QubesOS/qubes-issues/issues/2824#issuecomment-305138453)
* [1452](https://github.com/QubesOS/qubes-issues/issues/1452)

### Credits

This is based on the [original proposal] by [tokideveloper]. Additional improvements made by maiska & marmarta.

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