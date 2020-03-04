Translation Workflow
========================
*This Guide is under construction*

### Welcome 
Hello and thank you for your interest in translating Qubes OS!

Our translation process is handled through [Transifex], a translation platform used by many open source projects.

If you want to join us as a translator or reviewer, make an account at Transifex (https://www.transifex.com/otf/qubes) and tell us at the translation [mailing list][support] your account name and language(s) you are interested in. If you would like to help in other roles (see below), tell us on the mailing list, too.

If there are any questions you don't know whom to ask then also write to the translation [mailing list][support].

And please be patient - this guide is always a work in progress, and suggestions on improving it are always welcome!

## General workflow

1. Website maintainers and code maintainers update/upload untranslated strings to Transifex whenever they make changes (website) or a new version of a package is released (code)
2. Translators translate on Transifex, consulting the [Translation Guidelines] and [Translation Priority List].
3. Reviewers (important: a reviewer should never review their own translation!) review the translations, correct any problems and mark files as translated.
4. Translated files are automatically uploaded to the correct github repository via Transifex webhooks and GitHub API integration.

## Transifex specific steps

1. Can we mark specific difficult files with a lot of html code as needing special attention for reviewers? **TODO**
2. Done by project Transifex project maintainers: define and maintain [Transifex custom variables]. If some of them are not managable via Transifex, copy them to the [Translation Guidelines]! Actually even if they are, the list should be added to the Guidelines **TODO**

| Pattern [start] | Pattern [end] | Explanation | Example | 
| ---- | ----- | ------------- | ---------| 
| [ |  ]  | A markdown link | [I am a markdown link] or [denial-of-service (DoS) attacks][DoS] |
| \[ | ](/ | A markdown link | \[news post](/news/) |
| \](/ | /) | A markdown link | \[news post](/news/) |
| \[ | ](http  | A markdown link | \[email](https://groups.google.com/d/msg/qubes-devel/twkOEaMLtNI/lZyGx6_jFCEJ)|
| \](http | ) | A markdown link | \[email](https://groups.google.com/d/msg/qubes-devel/twkOEaMLtNI/lZyGx6_jFCEJ)|
| \[ | ](# | A markdown link | \[distrust the infrastructure](#what-does-it-mean-to-distrust-the-infrastructure)|
| \](#| ) | A markdown link | \[distrust the infrastructure](#what-does-it-mean-to-distrust-the-infrastructure)|
| ![ | ](/  | Image | !\[r2b2-kde-start-menu.png](/attachment/wiki/QubesScreenshots/r2b2-kde-start-menu.png)|
| ](/ | )  | A markdown link | !\[r2b2-kde-start-menu.png](/attachment/wiki/QubesScreenshots/r2b2-kde-start-menu.png)|
| \(http | ) | A markdown link | \[email](https://groups.google.com/d/msg/qubes-devel/twkOEaMLtNI/lZyGx6_jFCEJ)|
| \[ | \]:  | internal links | \[disposable qube]: http |
| https:// | / | external links | https://tails.boum.org/ | 
| http:// | / | external links | http://example.com/ |
| &#96; | &#96; | inline code | &#96;security-testing&#96; |
| &#96;&#96;&#96; | &#96;&#96;&#96; | syntax highlightning | untar the downloaded file &#96;&#96;&#96;tar xf install\_flash\_player\_11\_linux.x86_64.tar.gz&#96;&#96;&#96; |
| &#126;&#126;&#126;| &#126;&#126;&#126;| code/commandline snippet |  &#126;&#126;&#126;\n# qubes-dom-update qubes-core-dom0 qubes-manager\n# yum reinstall qubes-core-dom0\n# yum reinstall qubes-manager\n&#126;&#126;&#126; |
| &#126;&#126;| &#126;&#126;| strikethrough|  &#126;&#126;bla&#126;&#126;|
| * | * | emphasis italic|  * bla *|
| ** | ** | emphasis bold|  ** bla **|
| _ | _ | emphasis|  _ bla _|
| &#95;&#95; | &#95;&#95; | emphasis| &#95;&#95; bla &#95;&#95;   |
| {{ | }} | liquid variable/expression | {{ timespan\_human }} or {{ xsa_used &#124; round }} |
| < | > | html code snippet | \<table> |
| </ | > | html code snippet | \</th> |
| < | /> | html code snippet | &#60;https://ask.fedoraproject.org/en/question/88086/error-failed-to-synchronize-cache-for-repo-fedora/> |
| {% | %} | liquid expression | {% endif %} |
| $ gpg2 | .asc | import key | gpg2 --import /usr/share/qubes/qubes-master-key.asc |
| $ git | > | git related | $ git verify-tag \<tag name> |
| <a | \</a> | html specific |  | 
| <a class | \</a> | html specific |  | 
| \<a href= | > | html specific | | 
| <i class | \</i> | html specific | | 
| <img src= | > | html specific | |
| &#92;&#92; | &#92;&#92; | | |

3. Create language specific documentation file inside the qubes-translation submodule for the specific language to be maintained by translators as a README.md Refer to it from the general language specific guidelines**TODO **
4. Update the general contribution guidelines **TODO**


#### or via "Enter a custom variable" see [Transifex custom variables].

| Exact matches | Example |
| ---- | ------------- |
| \n---------------  (of different length)| Important Notes\n--------------- |
| \n=========================== (of different length) | Security Bulletin Checklist\n=========================== |
| ---------------  (of different length)| |
| =========================== (of different length) | |
| \n | new line
| all permalinks/redirects |  /doc/dispvm/ |
| all defined markdown links |  \[doc](/doc/dispvm/) |
| ### (of different length) | New issues should not be duplicates of existing issues ### |
| \&amp; (other ASCII chars?)| Download \&amp; Install |  
| &#124; | Pipe


 
## Translation project roles


| Type | [Tasks] |
| ---- | ------------- |
| Controller |  <ul><li>be available for problems/questions/improvements of the workflow</li><li>maintain this wiki and workflow information</li><li>assign roles and projects in Transifex to translators and reviewers</li><li>perform periodic overview of currently translated/obsolete/uploaded etc. content</li></ul> currently performed by https://github.com/marmarta |
| Translator | <ul><li>a [Transifex role][Transifex Translators] needs [Transifex account] </li><li>[Translation Priority List] shows the file to translate first</li><li>translate the files  using the Transifex interface and follow the [Translation Guidelines]</li><li>fully translate rather than partially</li><li>use machine translation as a base to speed up work</li></ul> |
| Reviewer | <ul><li>a [Transifex role][Transifex Reviewers] needs a [Transifex account]</li><li>correct translations if necessary</li><li>[Translation Priority List](#translation-priority-list) shows which file to review first</li><li>review fully translated files first</li><li>do not review own translations</li><li>consider all [Translation Guidelines] *carefully*</li><li> **Translator** and **Reviewer** for a given language should not be the same person</li></ul> |
|Tester | <ul><li>check links if their names are correct (and the links work), mostly done automatically, you can also use a Browser Addon such as </li><li>check the translated files in the *Test branch* for correct formatting</li><li>move to or merge with the *Master branch* (i.e. getting online)</li><li>After all tests have succeeded, the tester uploads the file to the official online website. If a test fails, the tester has to comment the mistake or open an issue via the Transifex interface</li></ul>|

## Translation Priority List

The following pages of the Qubes OS website have the highest translation priority:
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

This list may (and likely) will change in the future.

## Translation issue template

```
Language:
Affected files (name of the resource on transifex):
Steps to reproduce the behavior:
Expected or desired behavior:
Actual behavior:
General notes:
I have consulted the following relevant documentation:
I am aware of the following related, non-duplicate issues:
```


### Credits

This is based on the [original proposal] by [tokideveloper]. Additional improvements made by maiska & marmarta.



[support]: qubes-translation@googlegroups.com
[qubes on transifex]: https://www.transifex.com/otf/qubes/
[Transifex account]: https://www.transifex.com/signup/
[Translation Priority List]: ./#Translation-Priority-List
[Translation Guidelines]: ./#Translation-Guidelines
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
[Translation Guidelines]:https://github.com/maiska/qubes-translation-orga/wiki/Translation-Guidelines
[Translation Priority List]:https://github.com/maiska/qubes-translation-orga/wiki/Translation-Priority-List
[Transifex]:https://www.transifex.com
[Transifex custom variables]:https://docs.transifex.com/translation-checks/setting-translation-checks#section-custom-variables