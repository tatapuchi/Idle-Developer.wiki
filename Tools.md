```csharp
    public abstract class ToolBase : ModelBase, IDescriptive, IBuffing, IProgress, ICost
    {

        // Tool Specific Properties
        public abstract bool Proprietary { get; }


        // Descriptive Properties
        public abstract string Name { get; }
        public abstract string Description { get; }
        public abstract ModelBase.Difficulty Difficulty { get; }


        // Buff Properties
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