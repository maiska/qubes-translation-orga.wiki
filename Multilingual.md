### Tasks, ideas

1. add liquid expressions to yaml, [comment 6-2-2018]
2. add translated content disclaimer, or find the current one, [comment 9-2-2018] and [comment 27-5-2019]:
	- Create new layout(s) for translated pages, including a disclaimer about our inability to evaluate content in languages we can't read -> **TASK** ??
	- [Relevant code changes]: @andrewdavidwong *Instead of having a separate layout for this, I've moved the translation warning into an include, which will appear whenever translated: yes appears in the YAML header of the document.*
3. introduce signed commits for verified translation, [comment 6-2-2018]
4. [comment 26-5-2017]
5. [basic langswitch prototype]
6. [Xen Language policy] and [example in spanish] for technical terms. See also the following [discussion].
7. Keep 404 untranslated for simplicity reasons, [comment 28-1-2019]


### Open questions:

1. [Handling of transliterations, phonetic transcriptions, acronyms]
2. [Translations of attachments]: leave atttachments untranslated and close the issues? imo (@maiska) we do not need this

### Todos:

1. create small, clearly defined tasks and assign priorities


### Jekyll Plugins

1. From [Jekyll Resources](https://jekyllrb.com/resources/) there are a few plugin listings:
	- the most recent starred 31 is [polyglot](https://github.com/untra/polyglot)
	- others's last commits date back to 2014, 2016, 2018  
2. Another option is [multi language plugin](https://github.com/kurtsson/jekyll-multiple-languages-plugin)


[multi language plugin]:https://github.com/kurtsson/jekyll-multiple-languages-plugin
[polyglot]:https://github.com/untra/polyglot
[Jekyll Resources]:https://jekyllrb.com/resources/
[Translations of attachments]:https://github.com/QubesOS/qubes-issues/issues/4771
[Handling of transliterations, phonetic transcriptions, acronyms]:https://github.com/QubesOS/qubes-issues/issues/3931
[comment 28-1-2019]:https://github.com/QubesOS/qubes-issues/issues/4769#issuecomment-458258620
[discussion]:https://github.com/QubesOS/qubes-issues/issues/3931
[Xen Language policy]:https://wiki.xenproject.org/wiki/Help:Language_policy
[example in spanish]:https://wiki.xenproject.org/wiki/Xen_Overview/es
[basic langswitch prototype]:https://github.com/tokideveloper/langswitch-prototype
[comment 26-5-2017]:https://github.com/QubesOS/qubes-issues/issues/2652#issuecomment-304286327
[Relevant code changes]:https://github.com/QubesOS/qubesos.github.io/commit/2377d1c48843d7be3d3006fdd27daeefad9da4d0
[comment 27-5-2019]:https://github.com/QubesOS/qubes-issues/issues/2932#issuecomment-496054616
[comment 9-2-2018]:https://github.com/QubesOS/qubes-issues/issues/3548#issuecomment-364476268
[comment 6-2-2018]:https://github.com/QubesOS/qubes-issues/issues/3548#issuecomment-363555934