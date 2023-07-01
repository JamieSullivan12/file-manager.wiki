The Exam Document Manager (EDM) has the following features, organised by pages in the application:
* Splash screen (main document viewer)
* Document creator and viewer
* Document importer
* Settings


# Navigation sidebar

![image](https://github.com/JamieSullivan12/file-manager/assets/39234137/0c7286ca-a7b2-4799-a67e-ddc38fd79cb4)

The user can navigate through all pages in the program using the navigation sidebar.

To view a different page, simply click on the button corresponding to that page in the sidebar. The selected page is shown like so: `> page name <`.

The navigation sidebar can be collapsed (reduced in size) using the cross (╳). Clicking this cross once will reduce the size of the navigation sidebar to a single strip with a hamburger menu (☰). To return to the full-size sidebar, click the hamburger menu (☰)

![image](https://github.com/JamieSullivan12/file-manager/assets/39234137/f5729b51-aa04-48d7-b0e2-8613314b75d7)


# Splash screen (main document viewer)

![image](https://github.com/JamieSullivan12/file-manager/assets/39234137/aabbc49c-e4e8-4fc3-93cc-085b694eacc3)

### Examination document heirarchy

The splash screen lets the user view all examination documents they have added/imported in a hierarchical [treeview](https://en.wikipedia.org/wiki/Tree_view) shown below. 

The hierarchy includes:
* the **name** of the examination document
* the **year** of the examination document (when it was officially completed)
* the **completed date** of the examination document (when it was completed by the user). Blank if not completed
* the **percentage** mark achieved (by the user). Blank if no marks given
* the **grade** achieved (by the user). Blank if no marks or grade boundaries* given
* the **notes** inputted (by the user)

#### Row selection

Rows in the heirarchy can be selected by left clicking on them. The following events are possible:
* **single click**: will give the row a blue highlight to indicate it is selected. More than one row may be selected using SHIFT or CTRL alongise the left click
* **double click**: will open the selected examination document row in the document viewer tab

#### Sorting

Each column in the examination document heirarchy can be sorted by clicking (ONCE) on a column header. The column header can then be clicked again to reverse the sort.

**NOTE:** only one column can be sorted at a time. Blank fields in the columns are ignored during sort. All columns (excluding the date column) are sorted alphabetically, including numbers.

### Filtering

![image](https://github.com/JamieSullivan12/file-manager/assets/39234137/431c0130-3672-4f80-980b-1b2a004ac448)

The data in the examination document hierarchy can be filtered using the text box entry widgets (filter box) in the *Filter options* section. Plain text can be inserted into any filter box, and will immediately have an effect on the treeview. 

**NOTE:** Filters are not case sensitive. A blank entry into a filter box means no filter is applied. Multiple filters can be applied at once.'


### Average values

![image](https://github.com/JamieSullivan12/file-manager/assets/39234137/96472112-464c-49f7-9fab-419b9729be56)

Any past papers where mark and/or grade boundary* data is inserted is included in an average calculation shown below the examination document treeview. The grade boundaries* shown in the image above are for the International Baccalaureate Diploma Program course (1 - 7), however other subjects (e.g. A-Levels) will show other grade boundaries* (e.g. A*, A, B, C, D, E).

**NOTE:** All marks and grade boundaries are shown in percentage form. These percentages are automatically calculated from the given mark and/or grade boundaries* in the examination document viewer.


### Other options

![image](https://github.com/JamieSullivan12/file-manager/assets/39234137/ac9e0663-8cdb-4597-b2db-4cf0c6ef5661)

One or more rows in the examination document heirarchy can be selected using SHIFT+leftclick (multiple adjacent rows) or CTRL+leftclick (multiple select rows) alongside left click). The following actions can be completed on those selected rows by selecting the respective buttons:
* **Plot selected items (percentages)**: plot all selected rows on a <completed date (x-axis) and mark (y-axis) graph>. Dates and marks are both shown in ascending order from the origin of the graph.
* **Plot selected items (grades)**: plot all selected rows on a <completed date (x-axis) and grade (y-axis) graph>. Dates and grades are both shown in ascending order from the origin of the graph.
* **Delete selected items**: remove all selected rows permanently from the application's database. **WARNING:** this action cannot be undone. A confirmation box is shown to the user to prevent accidental deletion.


# Settings page

The settings page allows the user to change various configurations of the program. The following sub-pages are available in the application, as shown in the screen grab.

![image](https://github.com/JamieSullivan12/file-manager/assets/39234137/b2593cc5-8d6e-4d81-a7a6-4aa198cf5a0c)

* **Configuration**: modify core settings of the program
* **Subjects**: add/remove/modify the course subjects that are being used (e.g. mathematics, business, history)

## Configuration

![image](https://github.com/JamieSullivan12/file-manager/assets/39234137/24729dcd-a902-4596-9503-b05194c51748)

The configuration sub-page of the settings page allows for modification of the core application settings, including:
* **Course**: the academic course being used to store examination documents for. This is modified using a dropdown, showing available courses. New courses may be added using the following verified link.
* **Exam document path**: the path where examination documents are stored in a hierarchy. Can be changed using the *Browse* button. When the path is changed, any existing exam documents will be moved to the new location, and removed from the old one.

## Subjects

![image](https://github.com/JamieSullivan12/file-manager/assets/39234137/f9ce71f9-de65-4957-a655-082a39755bd9)

All subjects followed by the user should be added to the list of subjects in the settings page. This ensures each subject has a subject code (used in the file names). They also give autofill functionality when adding/modifying/importing examination documents in the application.

![image](https://github.com/JamieSullivan12/file-manager/assets/39234137/1d8ff1b2-3aeb-4645-8d65-72e4162d07b4)

### Adding a new subject (settings page)

To add a new subject:
* Type a subject name into the *Subject name* empty entry box (e.g. History - shown below).
* OPTIONAL: Type a subject code into the *Subject code* entry box (e.g. HI for History subject). **NOTE:** this is automatically generated if nothing is entered
* Press the Save button

**NOTE:** the Save button will produce warning messages if the subject name or code already exists, or the subject name entry box is left empty


<img width="803" alt="image" src="https://github.com/JamieSullivan12/file-manager/assets/39234137/81f8888e-daa3-400f-8eb3-7be9cb783c4b">

### Changing a subject name or code

Each subject name can be changed:
* Edit the pre-filled text in the subject name entry box for the desired subject.
* Pres the Save button

**NOTE:** a warning message is shown if the subject name is duplicate or empty

Each subject code can be changed:
* Edit the pre-filled text in the subject code entry box for the desired subject
* Press the Save button

**NOTE:** a warning message is shown if the subject code is duplicate or empty.

![image](https://github.com/JamieSullivan12/file-manager/assets/39234137/83a8c2db-88d1-4588-ad88-1bd57919b9b8)

### Deleting a subject

To delete a subject, press the Delete button.

Existing examination documents with that subject are not affected.

Subjects stored in examination documents in the EDM database are re-added to the subjects database at the following load. The subject code is automatically generated in this case


### Adding a new subject (automatic)

Subjects are automatically stored whenever a new examination document is added or imported (with a new subject name). Subject codes are also automatically created. Therefore, this menu need only be used for custom configuration as the setting is automatically managed by the program.
