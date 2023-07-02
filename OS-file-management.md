# Overview

Exam Document Manager interacts with the OS file explorer will adding, modifying and removing files to and from exam documents (see what is an exam document). 

Any files added to an exam document are *copied* to a file hierarchy managed by the application in the [selected path](https://github.com/JamieSullivan12/file-manager/wiki/Settings-(Page)#configuration).

The file hierarchy layers folders in order of metadata from each exam document. For example, the parent folder will detail course type (International Baccalaureate, A-Levels etc.), and then each subfolder after that will detail specific meta data (examination year, subject etc.). 

**NOTE**: if you have a good and reliable internet connection, you can even set the [path](https://github.com/JamieSullivan12/file-manager/wiki/Settings-(Page)#configuration) to be in a cloud service directory. This way, the files can be accessed from a mobile device or other computers without EDM.

# Example

The following example involves an International Baccalaureate Diploma Program examination document. Other courses may use different terminology and logic: 
* Year: 2018
* Session: May
* Timezone: 1
* Paper: 2
* Subject: Mathematics

The directory in which any attachments to this examination document are stored is:

`C:<<configured path>>\ExamDocumentManager\International Baccalaureate\Mathematics\2018\M\TZ1` (**NOTE:** this is on a Windows system. MacOS uses the same logic)

Note how each folder name concerns a particular piece of metadata from the examination document. Any attached files will be inserted into the `TZ1` document (the end of the hierarchy).