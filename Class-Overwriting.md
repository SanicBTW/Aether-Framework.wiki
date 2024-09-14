# Introduction

This feature is for sure the best feature in the modding framework currently, it allows you to overwrite existing classes with your own classes, making your application extremely moddable, you choose what's available to overwrite for the modders, ensuring security for the rest of the application, only allowing certain part of it to be modified externally.

This feature is my best attempt to port my friends modding system from Haxe using CPPIA, [check it out!](https://github.com/kwfnf/kfunkin/tree/master/source/kfunkin/modding)

Let's get to learn how to use it!

# Registering classes

In order to use this feature, you need to register the overridable classes in the registry, to do so you only have to run

```cs
ClassRegistry.RegisterOverridableClasses(Assembly.GetExecutingAssembly());
```

The reason why we do this is to scan the assembly for the [OverridableClass](https://github.com/SanicBTW/Aether-Framework/blob/master/AetherFramework/Attributes/OverridableClassAttribute.cs) attribute, which we'll learn about later.

You can use this function as many times as you want, everything will go to the [Class Registry](https://github.com/SanicBTW/Aether-Framework/blob/master/AetherFramework/ClassRegistry.cs) and will be able to get overriden.

# Overridable Class attribute

This attribute was made to be able to override classes easily, without having to extend any class or anything, now you'll learn how to use it.

## No constructor arguments

To mark a class without constructor arguments its as easy as just adding the attribute, check out the example:

```cs
[OverridableClass]
public class ExampleClass
{
    public ExampleClass()
    {
    }
    // Class Methods
}
```

now `ExampleClass` will get added to the `Class Registry` and will be able to get overriden.

## With constructor arguments

If your class requires constructor arguments, you need to pass the types of the arguments in the attribute, check the following example:

```cs
[OverridableClass(typeof(string), typeof(int))]
public class ExampleClass()
{
    public ExampleClass(string str, int num)
    {
    }
}
```

as you can see its pretty easy, you can add as many constructor arguments as you want to, this is made to help the [reflection of Class Registry](https://github.com/SanicBTW/Aether-Framework/blob/master/AetherFramework/ClassRegistry.cs#L120) when creating instances from overridable classes.

## Class overwritten event

In Aether Framework 1.0.0, 

