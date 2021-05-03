This is a static class located in the Idle.Resources assembly.

It holds strings that represent the path to directories in our directory structure for our resources.

## Members

### Fields

**`RootPath:`** This is the base path for our folder, it is where the directory structure branches off from.  
`(eg: C:\Users\Person\Idle-Developer)`

**`ImagesPath:`** This is the directory containing image resources.  
`(eg: C:\Users\Person\Idle-Developer\Images)`

**`LanguageImagesPath:`** This is the subdirectory in the Image directory that holds images specific to in-game languages like C# and Java.  
`(eg: C:\Users\Person\Idle-Developer\Images\Languages)`

---

### Properties

**`GetPaths:`** An `IEnumerable<string>` containing the fields mentioned above.

---

|--- Root Folder
     |--- Images Folder
          |--- Languages Folder
          |--- Frameworks Folder
          |--- Tools Folder
