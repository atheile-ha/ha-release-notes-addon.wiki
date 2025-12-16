**Considered features for updates in near future:**

* Summary in minimized release overview about how many new features, how many changes, how many open and how many fixed bugs in the respective release
* Color of categories can be changed manually
* Button to completely delete a release not in overview but appears on the bottom after putting the release in edit mode
* Sorting of categories in alphabetical order
* Widget fixes: Widget should only have the possibility to show but not edit anything. Standard view should be only latest release in minimized or extended form. Via button beneath "loading further releases" the rest of the release list should be shown (but only view not edit)
* Changing "Bearbeiten" button to smaller icon with pencil
* When adding additional entry in category, new entry should be added at the top of the list instead of the bottom
* Optimized behavior for known bugs: e.g. When existing bug from release 2 is documented to be solved in release 5, it should be automatically removed from any released higher than 5, if it was accidently added there by re-filing the fix release later (requires bug-ID management)



**Considered features backlog without fixed timing:**
* Creation of new categorie also in selection menu while creating a release
* Optimization of visual appearance in each category in a table based view with fixed colums and possibility to rearrange the entries via drag'n'drop
* Optimization of UI: field for new entries always on top. After hitting "add" the entry shall be added to the list beneath without further direct editing options - adding pencil icon for editing further information of entries in the list
* Adding separate section for documenting updates without using a dedicated Update-category
* Support of German and English language
* API for supporting automatic entries in release notes when updating component, integration, add-on etc. via HA update manager and automatic carry-over of release notes and details