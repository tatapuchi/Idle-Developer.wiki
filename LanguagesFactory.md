This class is used for the creation and setup of Language instances, this includes creating the object(eg: Kotlin) and setting its ImagePath property via an injected `ImagesProvider` dependency.

## Members

### Fields

---

- **`ImagesProvider _imagesProvider`**: This is an `ImagesProvider` dependency that is injected through the constructor, it is used to access the image resource paths for the Language instances we create.

### Methods

---

- **`CreateLanguages()`**: Returns an `IEnumerable<Language>` of the `Language` instances that have been created and set up.

- **`CreateLanguage<T>()`**: Returns a `Language` instance of type `T` that has been set up with the proper Image path corresponding to its type.