The following items should be added to the changelog for the next Toil release, at which point the list should be cleared. Add new items at the bottom:

# Version 9.2 Draft

## Changelog

### Highlighted Features Added

### Breaking Changes

### CWL

* Bump cwltool from 3.1.20250925164626 to 3.1.20251031082601 (#5407)
* CWL file import now handles `file:/path/to/file` URIs, and other cases where the input filename is not the same as the normalized candidate URI, when doing import on workers. (#5392)
* CWL file import on workers will no longer symlink tool-associated files. (#5410)

### WDL

* Toil now runs (some of) the WDL 1.2 spec tests (#5379, #5375)
* WDL import on workers now works (again?) (#5410)

### Kubernetes

### Dependencies

* Bump github/codeql-action from 2 to 4 (#5399)
* Update pytest-subtests requirement from <0.15,>=0.14.2 to >=0.14.2,<0.16 (#5404)

### Misc

* Fixed some typos found while updating the Debian package for Toil (#5403)
* Toil no longer crashes trying to search AWS when the Flatcar release feed is unavailable (#5411)



Thank you to our contributors: 

