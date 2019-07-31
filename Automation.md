### Automation

Here you can find issues regarding automating the translation workflow. 

#### From Github Issues 
Based on [comment](https://github.com/QubesOS/qubes-issues/issues/2925#issuecomment-374692323)

1. Process example.md, resulting in example-ready-for-transifex.md and example-yaml-front-matter.yml. 
2. Upload example-ready-for-transifex.md to Transifex. 
3. Download a (partially) translated file from Transifex into an appropriate path like de-DE/example-from-transifex.md. 
4. Do some checks on de-DE/example-from-transifex.md to ensure integrity. 
5. Process example-yaml-front-matter.yml using de-DE/example-from-transifex.md, resulting in de-DE/example-yaml-front-matter.yml. 
6. Process de-DE/example-from-transifex.md together with de-DE/example-yaml-front-matter.yml, resulting in de-DE/example-ready-for-jekyll.md.
7. Let de-DE/example-ready-for-jekyll.md be processed by Jekyll, resulting in de-DE/example-from-jekyll.html. 
8. Process de-DE/example-from-jekyll.html, resulting in de-DE/example-ready-for-going-live.html
9. THe file de-DE/example-ready-for-going-live.html may go live now. 


#### From [[Translation Workflow(Work in Progress)]]
 **TODO**





#### Scripts:
1. One repo for all translated languages, see [comment](https://github.com/QubesOS/qubes-issues/issues/2925#issuecomment-375133829), 
2. but automation scripts should be placed in \_utils directory in the main qubesos.github.io repo. 
 	- requirements from [comment](https://github.com/QubesOS/qubes-issues/issues/2925#issuecomment-374633815): 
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
	- [1](https://github.com/QubesOS/qubes-issues/issues/3548#issuecomment-364476268)
	- [file structure check post translation](https://github.com/QubesOS/qubes-issues/issues/3548#issuecomment-375065847)
	

#### Markdown, HTML specifics useful when automating

1. [HTML Headings](https://github.com/QubesOS/qubes-issues/issues/2925#issuecomment-375453122)


#### Problems:

1. [tranlsating fragments](https://github.com/QubesOS/qubes-issues/issues/3547#issuecomment-374270155)
 
#### Ideas

1. Automating also using travis? Pipelines?

#### Do not understand

1. [comment](https://github.com/QubesOS/qubes-issues/issues/2925#issuecomment-375784928)
2. [comment](https://github.com/QubesOS/qubes-issues/issues/2925#issuecomment-374628321) - one repo with different branches perhaps?