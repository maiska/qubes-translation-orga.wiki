**HINT**: This page is under construction (tokideveloper).

### Website elements concerning translation

This section describes the elements on the website concerning translation.

The elements (on documentation pages) are:

- There is an always-visible bar at the top of the page having links to translations named after the languages using the language codes from ISO 639-1.
  - Available translations (at least X% translated) are written in blue.
  - Unavailable translations (fewer than X% translated) are written in red.
- There is a banner just over the page content stating that this is an unverified translation since the Qubes OS developers can't read it.
- On the sidebar, there is a button labeled "Translate this Page" leading to the Transifex project where the Qubes OS website becomes translated.
- (Attachments shall not be translated for now.)



### Process elements concerning translation

This section describes the steps beginning at accepting a pull request P on [`qubes-os.github.io`](https://github.com/QubesOS/qubesos.github.io) till accepting the pull request of the translated version of P.

The steps are in general:

1. Accept a pull request (PR) on the repo [`qubes-os.github.io`](https://github.com/QubesOS/qubesos.github.io).
2. Process the updated/new files for making them appropriate for Transifex (the translation platform for the Qubes OS website).
3. Upload the processed files to Transifex.
4. Let translators and reviewers do their work on Transifex.
5. Download translated files regularily.
6. Check the downloaded files for some rules of consistency.
7. Put the checked files to the repo named like `qubes-translated`.
8. Let Jekyll render the HTML files automatically.
9. Proofread the rendered HTML files.


When a contributor submits a PR on `qubesos.github.io` and the PR has been accepted by the Qubes OS project then

1. (**TODO**: to be reviewed) the modified files will be automatically edited by a script (**TODO**: link) which inserts newline characters where heuristically appropriated (finished sentences). This way, each sentence will reside on its own line making the reuse of already translated sentences easier since Transifex can handle already translated lines.
