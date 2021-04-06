This page contains a list of interface in our models, and what they are used for.

## Description
**`IDescriptive`**

The IDescriptive interface handles the descriptions of a `language`, `framework`, `tool`, `job` or `project`.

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

---

* **`Difficulty:`** This is an enum that defines the difficulty of the concretion. 

`Easy` --> `Medium` --> `Hard` --> `Expert` --> `Nightmare`  
These enums are also indicative of how fast you will progress in the field.

---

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

```csharp
    public interface IProgress
    {

        public int XP { get; set; }

        public int Level { get; set; }

        public string Grade { get; set; }

    }
```

* **`XP:`** The experience points in the field

* **`Level:`** The level in the field, based on the amount of XP

---

* **`Grade:`** A letter or title based rank in the field, dependent on the level.   

For `Languages`, `Frameworks` and `Tools` the Grade progression would go `F` --> `D` --> `C` --> `B` --> `A` --> `S` --> `S+` --> `S++`  
For `Jobs` the Grade progression would go `Jr. Dev` --> `Sr. Dev` --> ... --> `Project Lead`  
For `Projects` the Grade progression would be randomized semantic versioning, eg: `v1.0.0` --> `v1.0.1` --> `v1.1.0` -> `v2.0.0` --> ... 

---


