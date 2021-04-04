A framework is a code framework that you can learn. It has a number of basic properties to it. It is the same as a Language, except that frameworks also have requirements, as in what languages, tools or even other frameworks are needed before you can learn this framework (As an example, you cannot go ahead and learn Vulkan without even knowing C or C++)

---
#### Descriptive Properties

**`Name:`** Every framework should have a name, examples include `"Vue.js"`, `"React.js"`, `"Xamarin"`, etc.  

**`Description:`** Every framework should provide a description of the framework 

**`Difficulty:`** An enum regarding the difficulty of the framework , ranging from `Easy` to `Nightmare`  

---

#### Buff-Related Properties

**`SpeedMult:`** A multiplier regarding how fast a learning session completes, can be scaled up or down depending on the framework, and is affected by buffs  

**`XPMult:`** A multiplier regarding how much XP is earned from each learning session, can be scaled up or down depending on the framework, and is affected by buffs  


**`Buffs:`** A list of buffs, that this frameworkcan be affected by

---

#### Levelling Properties

**`XP:`** XP in this framework, earned when completing a learning session, does nothing but contribute to the level in this framework

**`Level:`** Level in this framework, this dictates the grade in this frameworkand whether a player is proficient in this frameworkor not which results in jobs and projects being available

**`Grade:`** A letter based "rank" that shows the player's proficiency in a framework

---

#### Requirement Properties

**`Languages:`** Hashset<LanguageBase> containing the required languages for this framework, this will most likely actually be populated

**`Frameworks:`** Hashset<FrameworkBase> containing the required frameworks for this framework, this will probably always be an empty set, as I have never seen a framework where you need to know another framework just to learn it

**`Tools:`**  Hashset<ToolBase> containing the required tools for this framework, this may or may not be empty, as you may be required to know how to use, say Azure Quantum, if you wanted to learn the Microsoft QDK

---

#### Miscellaneous Properties

**`Cost:`** Every framework should also have a cost (in player XP) to unlock that framework, this could be scaled with a multiplier that depends on the player's level, to make it harder to unlock more frameworks as the game progresses  

---

In summary, frameworks are essentially the exact same as a language, but with requirements to learn them. All game mechanics are again, taken care of by the Buff System.

```csharp
public class ReactNative: FrameworkBase
{
    public override string Name {get; set;} // Set to "React Native"
    public override string Description {get; set;} // Set to "An app development framework for JavaScript, based on React.js"
    public override Difficulties Difficulty {get; set;} // Set to Difficulties.Easy

    public override float SpeedMult {get; set;} // Set to 0.8f
    public override float XPMult {get; set;} // Set to 1f
    public override List<BuffBase> Buffs {get; set;} // Set to contain JavaScriptBuff, WebBuff, LanguagesBuff

    public override int XP {get; set;} // Set to 0
    public override int Level {get; set;} // Set to 1
    public override string Grade {get; set;} // Set to "F"

    public override HashSet<LanguageBase> Languages {get; set;} // Set to contain HTML, CSS and JavaScript
    public override HashSet<FrameworkBase> Frameworks {get; set;} // Set to Empty Set
    public override HashSet<ToolBase> Tools {get; set;} // Set to Empty Set

    public override int Cost {get; set;} // Set to 850

}
```

**Major Frameworks:**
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

