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
