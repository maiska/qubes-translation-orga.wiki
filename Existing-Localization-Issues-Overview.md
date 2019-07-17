Here is an overview over Qubes OS issues labeled localization with some attempted summarization 

# Current in overview, wip

* [Translation Guidelines](https://github.com/QubesOS/qubes-issues/issues/2824) 
	-    [#2652](https://github.com/QubesOS/qubes-issues/issues/2652) -> create separate submodules
	-    [Old](https://github.com/QubesOS/qubes-issues/issues/2824#issuecomment-304813087) and new questions to be answered:
		+ how people can apply for one of the roles, do they need to be a known member of the community? 
		+ Where can they apply and who will be responsible for this?
		+ Is the mailing list still the main communication channel?
		+ Should github issues be used for issues :) 
	- Disclaimer: quality, responsibility etc. are up to the volunteers (the controller shall be the responsible one for such applications TODO)
	- [group discussion TODO](https://groups.google.com/forum/#!topic/qubes-devel/a4gg3g4UuJg/discussion)

# Next
* [Transifex use issue](https://github.com/QubesOS/qubes-issues/issues/3548)

### Qubes Site translation issues:

* [Automating](https://github.com/QubesOS/qubes-issues/issues/1452)
	- Transifex included support for [markdown](https://docs.transifex.com/formats/markdown) 
	    + including GFM
	    + Transifex treats each line in a list as a single string and hides list markers in the Editor
	    + Each item in a GFM task list will also be treated as a single string, with the checkbox elements 
	    + Transifex will treat each code block as a single string
	    + HTML tables will be treated as a single string &  Transifex treats each cell in a GFM table as a standalone string
	 - transifex support for [HTML](https://docs.transifex.com/translation/html-files)
        	+ **TODO**
     - each sentence on a separate line [tool](https://github.com/gsganden/sentence_separator)
* [Remove line breaking](https://github.com/QubesOS/qubes-issues/issues/2639)
* [Untrusted translation submodule](https://github.com/QubesOS/qubes-issues/issues/2925)
* [Transifex push access](https://github.com/QubesOS/qubes-issues/issues/2926)
    - Give Transifex push access to the new submodule (#2925) for uploading translated files -> should this not be done via script 
* [Website multilingual impl](https://github.com/QubesOS/qubes-issues/issues/1333)
* [Website multilingual impl submodules script](https://github.com/QubesOS/qubes-issues/issues/2927)
* [Website multilingual impl](https://github.com/QubesOS/qubes-issues/issues/2930)
* [Unverified tranlsation warning](https://github.com/QubesOS/qubes-issues/issues/2932)
* [Links](https://github.com/QubesOS/qubes-issues/issues/3547 )
* [Special terms etc](https://github.com/QubesOS/qubes-issues/issues/3931)
* [Code blocks etc](https://github.com/QubesOS/qubes-issues/issues/4038)
* [Trim strings](https://github.com/QubesOS/qubes-issues/issues/4768) 
* [404 page](https://github.com/QubesOS/qubes-issues/issues/4769)
    - obsolete? low prio?
* [Doc Website Links](https://github.com/QubesOS/qubes-issues/issues/4770)
* [Attachments etc](https://github.com/QubesOS/qubes-issues/issues/4771)
	 

### Qubes Manager translation issues:

* [Special chars](https://github.com/QubesOS/qubes-issues/issues/1059) 
* [spanish skeleton translation](https://github.com/QubesOS/qubes-manager/blob/master/qubesmanager/i18n/qubesmanager_es.ts)	
* [GUI audio conf to QM](https://github.com/QubesOS/qubes-issues/issues/2304)
* [Change DispVM to DisposableVM](https://github.com/QubesOS/qubes-issues/issues/2671)
* [No abbr](https://github.com/QubesOS/qubes-issues/issues/1776) 

### Closed but relevant issues:

* [QM translation](https://github.com/QubesOS/qubes-issues/issues/2599) 
* [Implement website translations](https://github.com/QubesOS/qubes-issues/issues/2652)
* [Publish per-page hit counts](https://github.com/QubesOS/qubes-issues/issues/2711)
* [Layout for translated pages](https://github.com/QubesOS/qubes-issues/issues/2928)
	- Create new layout(s) for translated pages, including a disclaimer about our inability to evaluate content in languages we can't read -> **TASK**
	- [Relevant code changes](https://github.com/QubesOS/qubesos.github.io/commit/2377d1c48843d7be3d3006fdd27daeefad9da4d0): Andrew:  *Instead of having a separate layout for this, I've moved the translation warning into an include, which will appear whenever translated: yes appears in the YAML header of the document.*


[All qubes issues labeled localization & open](https://github.com/QubesOS/qubes-issues/labels/localization)
 
	 