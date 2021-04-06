This page contains a list of interface in our models, and what they are used for.

## Description
**`IDescriptive`**

The IDescriptive interface handles the descriptions of a language, framework, tool, job or project.

```csharp
    public interface IDescriptive
    {

        public string Name {get;}

        public string Description { get; }

        public Difficulty Difficulty { get; }

    }
```

* **`Name:`** This is the name of the concretion

* **`Description:`** This is a string that provides the description of the concretion

* **`Difficulty:`** This is an enum that defines the difficulty of the concretion. 

This interface is implemented by most models as its purpose is to provide information about concretions, eg: Information about a programming language.

```csharp
   public class ExampleLanguage: IDescriptive 
   {

       public string Name => "ProLang";

       public string Description => "The best programming language";

       public Difficulty Difficulty => Difficulty.Hard;

   }
```


## Progression
**`IProgress`**

This IProgress interface defines members for in-game progression (levelling and ranks)
