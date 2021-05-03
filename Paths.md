This is a static class located in the Idle.Resources assembly.

It holds strings that represent the path to directories in our directory structure for our resources.

## Members

### Fields

**`RootPath:`** This is the base path for our folder, it is where the directory structure branches off from. We use the `Environment.SpecialFolder.LocalApplicationData` enum, to obtain the first bit of the directory, and append a `\Resources`.  
`(eg: C:\Users\Person\Resources)`

**`ImagesPath:`** This is the directory containing image resources.  
`(eg: C:\Users\Person\Resources\Images)`

**`LanguageImagesPath:`** This is the subdirectory in the Image directory that holds images specific to in-game languages like C# and Java.  
`(eg: C:\Users\Person\Resources\Images\Languages)`

---

### Properties

**`GetPaths:`** An `IEnumerable<string>` containing the fields mentioned above.
