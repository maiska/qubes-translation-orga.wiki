### Automation

Here you can find issues regarding automating the translation workflow. 


#### Scripts:
1. One repo for all translated languages, see [comment 22-03-2018], 
2. but automation scripts should be placed in [utils dir].
 	- requirements from [comment 20-03-2018]: 
 		+ download new content from transifex, 
 		+ prepend and/or validate frontmatter (layout, urls, redirect etc - to make sure it wont hijack content from other language, especially English), 
 		+ then commit to repository with translated content.
3. Existing scripts
	- check for broken links
	- check for wrong camel links
	- spellcheck
	- fix old links
	- fix zero width space
4. Further possible requirements:
	- [1]
	- [file structure check post translation]
	- [unwrap docs for translation], be wary of [code blocks] and just read the whole previous discussion if needed, also see [[Useful Resources]]
	- [proposed procesing of files]
	- fetch translated files via transifex api vs [#2926 Give Transifex push access to the new submodule for uploading translated files]
	- [#2927 Extend update-submodules script to cover translated pages], resides in [utils dir]
	- [update language switching mechanism]


#### Synchronization:
1. [semi-automated]
2. [#2926 Give Transifex push access to the new submodule for uploading translated files] -> just fetch via script and transifex api?

#### Markdown, HTML specifics useful:

1. [HTML Headings]

#### Problems:

1. [translating fragments]
 
#### Further ideas:

1. Automating also using travis? Pipelines?

#### Needs clarification

1. [comment 23-03-2018]
2. [comment 20-03-2018] - one repo with different branches perhaps?

#### From [[Translation Workflow]]
1. **TODO**
2. r





[comment 22-03-2018]: https://github.com/QubesOS/qubes-issues/issues/2925#issuecomment-375133829
[utils dir]: https://github.com/QubesOS/qubesos.github.io/tree/master/_utils
[1]: https://github.com/QubesOS/qubes-issues/issues/3548#issuecomment-364476268
[comment 20-03-2018]: https://github.com/QubesOS/qubes-issues/issues/2925#issuecomment-374633815)
[file structure check post translation]: https://github.com/QubesOS/qubes-issues/issues/3548#issuecomment-375065847)
[unwrap docs for translation]: https://github.com/QubesOS/qubes-issues/issues/2639#issuecomment-478276492)
[code blocks]: https://github.com/QubesOS/qubes-issues/issues/2639#issuecomment-478277618
[proposed procesing of files]: https://github.com/QubesOS/qubes-issues/issues/2925#issuecomment-374692323
[#2926 Give Transifex push access to the new submodule for uploading translated files]: https://github.com/QubesOS/qubes-issues/issues/2926
[#2927 Extend update-submodules script to cover translated pages]: https://github.com/QubesOS/qubes-issues/issues/2927
[update language switching mechanism]: https://github.com/QubesOS/qubes-issues/issues/2930#issuecomment-316965383
[semi-automated]: https://github.com/QubesOS/qubes-issues/issues/2639#issuecomment-445507156
[#2926 Give Transifex push access to the new submodule for uploading translated files]: https://github.com/QubesOS/qubes-issues/issues/2926
[HTML Headings]: https://github.com/QubesOS/qubes-issues/issues/2925#issuecomment-375453122
[translating fragments]: https://github.com/QubesOS/qubes-issues/issues/3547#issuecomment-374270155
[comment 23-03-2018]: https://github.com/QubesOS/qubes-issues/issues/2925#issuecomment-375784928
[comment 20-03-2018]: https://github.com/QubesOS/qubes-issues/issues/2925#issuecomment-374628321