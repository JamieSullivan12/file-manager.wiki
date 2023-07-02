Importing examination documents is a faster and easier way of bulk-adding examination documents, as opposed to [manually adding](https://github.com/JamieSullivan12/file-manager/wiki/Documents-(Page)#creating-a-new-examination-document) each examination document. 

![image](https://github.com/JamieSullivan12/file-manager/assets/39234137/fb619d50-3340-4b7b-b326-f1f50fecf508)

**WARNING**: adding too many examination documents may significantly slow down the application each time it is loaded.

# Importing

To bulk-import a set of examination documents, they need to already be in an organised file hierarchy following a course-specific naming convention (usually downloaded files from the internet will follow course-specific conventions). 

## Selecting the directory 

Press *Browse directory* and select the top-level directory which contains all the examination documents you wish to import. **WARNING**: only import one subject worth of files at a time.

Once selected, the application will scan all files in the selected hierarchy, extracting important information from all folders and files. A set of examination documents are then generated, and the files attached to them. The results of this are shown in the treeview below the import button.

![image](https://github.com/JamieSullivan12/file-manager/assets/39234137/2a305609-a2e6-44bd-a67f-61cca2c08ea2)

## Cleaning the import

The import may misplace certain files or folders. The user may modify the treeview rows using the following commands:
* COPY: copy one or more selected rows into the clipboard (copying a parent row will copy all children)
* CUT: copy one or more selected rows into the clipboard, which will then be removed upon paste (copying a parent row will copy all children)
* PASTE: paste all rows from the clipboard under a selected parent or next to a selected child
* REMOVE: remove all selected rows
* SELECT EMPTY ITEMS: highlight/select all parents without any children
* INVERT SELECTED: highlight/select all non-selected children rows which un-selecting all selected children rows

## Finalising

To complete the import, enter the subject name for the examination documents being imported. Then press Import. 

If the import is successful, the [main page](https://github.com/JamieSullivan12/file-manager/wiki/Home-(Page)) is shown with all imported examination documents shown in the [heirarchy](https://github.com/JamieSullivan12/file-manager/wiki/Home-(Page)#examination-document-heirarchy).