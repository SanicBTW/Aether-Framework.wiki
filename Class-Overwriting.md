# Introduction

This feature is for sure the best feature in the modding framework currently, it allows you to overwrite existing classes with your own classes, making your application extremely moddable, you choose what's available to overwrite for the modders, ensuring security for the rest of the application, only allowing certain part of it to be modified externally.

This feature is my best attempt to port my friends modding system from Haxe using CPPIA, [check it out!](https://github.com/kwfnf/kfunkin/tree/master/source/kfunkin/modding)

Let's get to learn how to use it!

# Class Registry Item

First of all, you need to learn what this object is, a [Class Registry Item](https://github.com/SanicBTW/Aether-Framework/blob/master/AetherFramework/Data/ClassRegistryItem.cs) is an object that represents a class that can be overwritten, it keeps a reference to the default class to be able to reset to the default class whenever is needed.

# Registering classes

In order to use this feature, you need to register the overridable classes in the registry, to do so you only have to run

```cs
ClassRegistry.RegisterOverridableClasses(Assembly.GetExecutingAssembly());
```

The reason why we do this is to scan the assembly for the [OverridableClass](https://github.com/SanicBTW/Aether-Framework/blob/master/AetherFramework/Attributes/OverridableClassAttribute.cs) attribute, which we'll learn about later.

You can use this function as many times as you want, everything will go to the [Class Registry](https://github.com/SanicBTW/Aether-Framework/blob/master/AetherFramework/ClassRegistry.cs) and will be able to get overriden.

# Overridable Class attribute

This attribute was made to be able to override classes easily, without having to extend any class or anything, now you'll learn how to use it.

To mark a class as overridable is extremely easy, you only need to add the attribute as seen in the example:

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

## Note

With 1.1 there's no need to add the constructor argument types to the attribute, please check the [1.0 to 1.1 migration guide](https://github.com/SanicBTW/Aether-Framework/wiki/Migration-1.0-to-1.1#overridable-class-attribute) for more information

# Generic Assist Attribute

With 1.1, this attribute was added in order to support generics to a point where you can use them properly, the way you use it is pretty easy, check the following example:

```cs
[OverridableClass]
[GenericAssist(typeof(string)]
public class Class1<T>
{
 public Class1(T value)
 {
 }
}
```

now when loading up the overridable classes, this class will be saved as `[Class1][string]`, when calling CreateInstance of the generic class, you need to pass the proper generic type to the class so the registry can get the correct registry item, if not, it will crash.

You can add as many arguments as you want in the attribute, the attribute is only there to let the framework know WHICH types you will use 100% when developing the app.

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

# Class overwritten event

You can listen for the event through the Event Manager, it gives you a `ClassRegistryItem`, this can be useful to identify the default class of the class you've just overwritten.

This event gets fired each time you overwrite a class through `ClassRegistry.OverwriteClass`, you can use the event to refresh your application and recreate any instance that was created through `ClassRegistry.CreateInstance`.

## Note

The event place changed with 1.1, please check the [1.0 to 1.1 migration guide](https://github.com/SanicBTW/Aether-Framework/wiki/Migration-1.0-to-1.1#class-overwritten-event)

# Limitations

Overwriting an already overwritten class can lead to unexpected behaviour, the framework is missing a security check to avoid this behaviour, it's expected to release with 1.1.1 or with 1.2.0, but for now you should be careful on what classes you overwrite and which mod overwrites it.

This approach makes you, the developer, increase the code for making a class be properly overwritten and moddable, but the result its totally worth it.

# The end

Now that you know how to use the Class Registry, you can go to the next topic, the [Mod Loader](https://github.com/SanicBTW/Aether-Framework/wiki/Mod-Loader).