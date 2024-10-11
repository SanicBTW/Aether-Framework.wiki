# Aether Framework - Migration Guide : 1.0 -> 1.1

This migration guide will help you move to the new update, it doesn't change that much but still breaks some old API usage.

# Updated

## Overridable Class Attribute

In this version, the attribute doesn't need any other parameter, so all your calls should convert from:

```cs
[OverridableClass([typeof(Type), typeof(Type)])]
```

to

```cs
[OverridableClass]
```

## Class Overwritten Event

In the version 1.1, this event was moved to be an event inside the Event Manager, this is used to avoid mixing up events, to update your handling, change any

```cs
ClassRegistry.ClassOverwritten += ev;
```

to

```cs
EventManager.Register<ClassOverwrittenEvent>(handler);
```

# Added

## Generic Assist Attribute

If you had a generic class you wanted to mark as overridable in the previous version and you couldn't get your way through, in this version you'll be able to!

In this version the `GenericAssistAttribute` was added in order to help the framework construct generics, in order to use it it's pretty easy:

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

this will tell the framework to construct a generic type of the type string, meaning it would be turned to: `[Class1][string]`, when calling `CreateInstance` make sure the value matches to get the propert generic type, in this case `[Class1][string]`

# The end

That's it for this guide, pretty basic update if you ask me, next update should be a good one for some stuff, i'll be looking on it, for now enjoy 1.1!