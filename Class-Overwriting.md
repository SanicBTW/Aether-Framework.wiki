# Introduction

This feature is for sure the best feature in the modding framework currently, it allows you to overwrite existing classes with your own classes, making your application extremely moddable, you choose what's available to overwrite for the modders, ensuring security for the rest of the application, only allowing certain part of it to be modified externally.

This feature is my best attempt to port my friends modding system from Haxe using CPPIA, [check it out!](https://github.com/kwfnf/kfunkin/tree/master/source/kfunkin/modding)

Let's get to learn how to use it!

# Class Registry Item

First of all, you need to learn what this object is, a [Class Registry Item](https://github.com/SanicBTW/Aether-Framework/blob/master/AetherFramework/Data/ClassRegistryItem.cs) is an object that represents a class that can be overwritten, it keeps a reference to the default class to be able to reset to the default class whenever is needed.

As you can see in the class, the references are saved as an object since I don't know how to properly use generics in C# (not like Haxe atleast), but I take advantage of C#'s base object class.

# Registering classes

In order to use this feature, you need to register the overridable classes in the registry, to do so you only have to run

```cs
ClassRegistry.RegisterOverridableClasses(Assembly.GetExecutingAssembly());
```

The reason why we do this is to scan the assembly for the [OverridableClass](https://github.com/SanicBTW/Aether-Framework/blob/master/AetherFramework/Attributes/OverridableClassAttribute.cs) attribute, which we'll learn about later.

You can use this function as many times as you want, everything will go to the [Class Registry](https://github.com/SanicBTW/Aether-Framework/blob/master/AetherFramework/ClassRegistry.cs) and will be able to get overriden.

# Overridable Class attribute

This attribute was made to be able to override classes easily, without having to extend any class or anything, now you'll learn how to use it.

## Without constructor arguments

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
    // Class methods
}
```

as you can see its pretty easy, you can add as many constructor arguments as you want to, this is made to help the [reflection of Class Registry](https://github.com/SanicBTW/Aether-Framework/blob/master/AetherFramework/ClassRegistry.cs#L120) when creating instances from overridable classes.

## Class overwritten event

Inside the Class Registry, you'll find an event that passes a `ClassRegistryItem`, this can be useful to identify the default class of the class you've just overwritten.

This event gets fired each time you overwrite a class through `ClassRegistry.OverwriteClass`, you can use the event to refresh your application and recreate any instance that was created through `ClassRegistry.CreateInstance`.

# How to use

You can overwrite classes anywhere in your application, a mod, a shared library, anywhere, making this extremely dynamic, to get to know how to use it, let's see a simple example:

```cs
[OverridableClass]
public class HelloWorld
{
    public virtual void DoSomething()
    {
        Console.WriteLine("Hello World!");
    }
}
```

now, since the class contains the needed attribute, it should be in the Class Registry already, so now let's get to make another class that overwrites that behaviour:

```cs
// HelloWorld has the attribute, so you don't need to add it to the class that extends it
public class HelloHell : HelloWorld
{
    public override void DoSomething()
    {
        Console.WriteLine("Hello Hell!");
    }
}
```

now that we have a class that modifies the default behaviour, let's overwrite the base class:

```cs
ClassRegistry.OverwriteClass<HelloWorld, HelloHell>();
``` 

once you've overwritten the base class, you need to create it as seen here:

```cs
HelloWorld instance = ClassRegistry.CreateInstance<HelloWorld>();
```

easy! now when executing `DoSomething` from the class it should print out "Hello Hell!"

```cs
instance.DoSomething(); // "Hello Hell!"
```

and voila, it's easy as that.

# Limitations

Overwriting an already overwritten class can lead to unexpected behaviour, the framework is missing a security check to avoid this behaviour, it's expected to release with 1.0.1 or with 1.1.0, but for now you should be careful on what classes you overwrite and which mod overwrites it.

This approach makes you, the developer, increase the code for making a class be properly overwritten and moddable, but the result its totally worth it.

# The end

Now that you know how to use the Class Registry, you can go to the next topic, the [Mod Loader](https://github.com/SanicBTW/Aether-Framework/wiki/Mod-Loader).