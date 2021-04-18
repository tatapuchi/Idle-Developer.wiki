A language is a programming language that you can learn. It has a number of basic properties to it.

Note: Some languages may only be available once the player has reached a certain level

---
#### Descriptive Properties

**`Name:`** Every language should have a name, examples include `"C#"`, `"Java"`, `"C++"`, etc.  

**`Description:`** Every language should provide a description of the language  

**`Difficulty:`** An enum regarding the difficulty of the language, ranging from `Easy` to `Nightmare`  

---

#### Buff-Related Properties `To be implemented`

**`SpeedMult:`** A multiplier regarding how fast a learning session completes, can be scaled up or down depending on the language, and is affected by buffs  

**`XPMult:`** A multiplier regarding how much XP is earned from each learning session, can be scaled up or down depending on the language, and is affected by buffs  


**`Buffs:`** A list of buffs, that this language can be affected by

---

#### Levelling Properties

**`XP:`** XP in this language, earned when completing a learning session, does nothing but contribute to the level in this language

**`Level:`** Level in this language, this dictates the grade in this language and whether a player is proficient in this language or not which results in jobs and projects being available

**`Grade:`** A letter based "rank" that shows the player's proficiency in a language

---

#### Miscellaneous Properties

**`Cost:`** Every language should also have a cost (in player XP) to unlock that language, this could be scaled with a multiplier that depends on the player's level, to make it harder to unlock more languages as the game progresses  

---

Language is probably the simplest of all the fields of study, this is due to the fact that there are not really any "requirements" to unlock a language, unlike a framework, where you need to know the required languages to be able to unlock it. 

#### Buff System `To be implemented`

Languages may affect other languages, for example, learning C# to a certain degree of proficiency may result in a buff effect for all .NET languages and frameworks, this would simply be done by having a Buff object (say DotNetBuff) in our C# subclass that takes in the required level for it to activate, and that would be it. The languages and frameworks would already have this Buff in their Buffs list so they would be affected by it. Validation logic for the required level of a language could also be placed around the Buff object, such that it only get instantiated if the condition is met (eg: C# is at level 10 or above)

Buffs essentially provide a really easy way to implement game mechanics, such as increased XP and speed of sessions as you progress, learn similar languages/frameworks, buy items, learn tools, finish projects, etc. This will allow us to keep game mechanics simple and clean.

```csharp
public class CSharp: LanguageBase
{
    public override string Name {get; set;} // Set to "C#"
    public override string Description {get; set;} // Set to "A .NET language"
    public override Difficulties Difficulty {get; set;} // Set to Difficulties.Medium

    public override float SpeedMult {get; set;} // Set to 0.3f
    public override float XPMult {get; set;} // Set to 0.6f
    public override List<BuffBase> Buffs {get; set;} // Set to contain DotNetBuff, LanguagesBuff

    public override int XP {get; set;} // Set to 0
    public override int Level {get; set;} // Set to 1
    public override string Grade {get; set;} // Set to "F"

    public override int Cost {get; set;} // Set to 500

}
```

**Major Languages:**
* HTML
* CSS
* JavaScript
* PHP
* Python
* Ruby
---
* Kotlin
* Swift
* Objective C
---
* C++
* Java
* C#
---
* C
* x86

---

As shown above, languages can be organized into a couple main categories, some fitting within multiple categories:

* Web Development
* Data Science
* App Development
* Game Development
* General Purpose
* Low Level

However there is no real need to categorize them as such, because there are not that many languages and really this would only be used descriptively.
However we should mention these categories in the descriptions of the languages, so we can provide a shred of actual information along with whatever jokes and sarcasm goes into the descriptions.

`Eg: "HTML. Possibly one of the hardest languages ever created, only a few have achieved competence in this nigh incomprehensible web markup language. You should go hack NASA now, with HTML they wont even see it coming, they probably won't care either."`


