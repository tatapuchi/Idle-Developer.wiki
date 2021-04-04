The base class for all Models is the abstract class `ModelBase`.
This defines properties which are common for all Models such as ID which is decorated by an `AutoIncrement` attribute. <br/>
![image](https://user-images.githubusercontent.com/35541212/113522858-36b5ee80-95a4-11eb-962d-e5e9112f1084.png)

There are also some types and interfaces declared. <br/>
![image](https://user-images.githubusercontent.com/35541212/113523200-ab8a2800-95a6-11eb-91ab-ed5308544cf9.png)

The different types which are distinguish are:
- Languages
- Frameworks
- Tools

# Languages

As an abstract base class we will use `LanguageBase`. <br/>
This implements few interfaces. <br/>
It is important that some interface members are re-defined as abstract members. <br/>
![image](https://user-images.githubusercontent.com/35541212/113522916-ac21bf00-95a4-11eb-80ad-1294fe34e572.png)

Every concretion will implement the abstract re-defined members and initialize it with read only values. <br/>
This concept can be easily applied to other languages as well. <br/>
Adding new languages is easy. Just subclass from `LanguageBase`, override the properties and assign values. <br/>
![image](https://user-images.githubusercontent.com/35541212/113523023-8d6ff800-95a5-11eb-804a-c5f6fbeb0f73.png)

A code example of creating a new language:
```cs
public class NewLanguage : LanguageBase
{
    public override string Name => nameof(NewLanguage); // or use a string as some class names cant be used like (C++)
    public override string Description => "This is a super new and cool language ;)";
    public override Difficulty => Difficulty.Hard;
    public override int Cost => 100;
}
```
