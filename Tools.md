A tool is a tool that you can learn in game, unlike languages and frameworks tools can be free or proprietary. Meaning that they can either bought with player XP or Coins. In addition to this, another interesting feature of tools is the ability to upgrade to better versions (which may be propreitary), an example of this is going from `GitHub` --> `GitHub Pro` --> `GitHub Teams` --> `GitHub Enterprise` --> `GitHub One`, `IntelliJ Commmunity` --> `IntelliJ Ultimate`, etc.

```csharp
    public abstract class ToolBase : ModelBase, IDescriptive, IBuffing, IProgress, ICost
    {

        // Tool Specific Properties
        public abstract bool Proprietary { get; }


        // Descriptive Properties
        public abstract string Name { get; }
        public abstract string Description { get; }
        public abstract ModelBase.Difficulty Difficulty { get; }


        // Buff Properties (To Be Implemented)
        private float _xpMult = 1f;
        public float XPMult { get => _xpMult; set => _xpMult = value; }
        private float _speedMult = 1f;
        public float SpeedMult { get => _speedMult; set => _speedMult = value; }
        public abstract List<BuffBase> Buffs { get;}


        // Progression Properties
        private int _xp = 0;
        public int XP { get => _xp; set => _xp = value; }

        private int _level = 1;
        public int Level { get => _level; set => _level = value; }

        private string _grade = "F";
        public string Grade { get => _grade; set => _grade = value; }


        // Miscellaneous Properties
        public abstract int Cost { get; }

    }
```