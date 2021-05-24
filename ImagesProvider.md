This is a resource access class, concerned with providing paths to images.

## Members

### Fields

---
This class contains multiple strings containing the paths to various resources.

- **`Dictionary<Type, string> _resources`**: Contains the mapping for a type to its image path. (Eg: C# -> C# image)


### Methods

---

- **`GetResourceNameOrFallBack<T>()`**: Returns the resource path that matches the type provided in the type parameter.

- **`GetStream(string resourceName)`**: Returns a stream for a specified resource. The path to the resource is specified as a parameter.