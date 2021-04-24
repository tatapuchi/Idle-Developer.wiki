Migrators are the safety net of our DB data access system, in the case that a table is not present it will check and add the table, if we decide to add more stuff later on, then it is what allows us to update the table structures on the mobile devices of our users, etc.

---

### LanguageMigrator

This class allows us to create a table of **`Languages`**, using the **`Migrate()`** method.
If the languages table is present, it will proceed to add a List of languages into the table given that those languages are not already present.

---

**Note: Currently, for DEBUG mode, all migrators will first drop the table in question, and then check to see if the table is there or not** 