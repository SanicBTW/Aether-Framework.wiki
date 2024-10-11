# Introduction

This is another great feature of this framework and probably the only thread safe thing in the whole framework :sob:

This event system handles 2 types of events:

- Global Events
- Targeted Events

but you might wanna know how to create your own events, let's get started with it then.

# Custom Global Events

First of all, global events MUST inherit the [Event](https://github.com/SanicBTW/Aether-Framework/blob/master/AetherFramework/Events/Event.cs) class, this contains essential fields for the Event Manager but YOU handle the data accordingly, it doesn't contain any funky variable to save the data, you make it:

```cs
public class ImportantEvent : Event
{
 public readonly dynamic SomeData; // If you want to make it readonly to increase the security or something
 public ImportantEvent(dynamic someData)
 {
  SomeData = someData;
 }
}
```

# Custom Targeted Events

This type of events also need to inherit a base class, the [TargetedEvent](https://github.com/SanicBTW/Aether-Framework/blob/master/AetherFramework/Events/TargetedEvent.cs) class, targeted event itself already inherits from `Event` but we won't talk about that since it's only for the event cancellation and such, but this type of event requires a target `IMod`, can be null for intent based events (topic for later), for now have an easy example:

```cs
public class ImportantModEvent : TargetedEvent
{
 public readonly dynamic ImportantData;
 public ImportantModEvent(dynamic importantData) : base(null)
 {
  ImportantData = importantData;
 }
}
```

# Custom event behaviour

On both event types, there's a function that can be used to apply default values before modifying the end value the application will use, check the following example:

```cs
public class DamageEvent : Event
{
  public int DamageAmount { get; private set; }
    
  public DamageEvent(int damageAmount)
  {
    DamageAmount = damageAmount;
  }

  public override void Adjust()
  {
    // Adjust the damage amount, for example by applying a global multiplier
    DamageAmount = (int)(DamageAmount * 0.9); // Apply a 10% reduction
  }
}

private void OnDamageEvent(DamageEvent e)
  {
    if (!e.IsCancelled) // Check if the event has been cancelled by another handler
    {
      e.Adjust();  // Apply any global adjustments first
      e.DamageAmount = (int)(e.DamageAmount * 0.5); // Further reduce damage by 50%
    }
  }

DamageEvent damageEvent = new DamageEvent(100); // Initial damage is 100
EventManager.TriggerGlobalEvent(damageEvent);

Console.WriteLine($"Final Damage: {damageEvent.DamageAmount}");
```

## Event cancelling

When cancelling an event, the event manager will stop propagating the event to the next handlers in the queue, now that you know all of this, you're ready to listen to your new fresh events!

# Registering global events

To register a listener for global events it's pretty easy:

```cs
EventManager.Registry<EventType>(EventRegistryType.GLOBAL, handler);
private void handler(EventType ev)
{
 // access the event
}
```

dispatching a global event it's easy too:

```cs
EventManager.TriggerGlobalEvent(new EventType(data));
```

and in case you want to remove the added handler to the event:

```cs
EventManager.Unregister<EventType>(EventRegistryType.GLOBAL, handler);
```

The good thing about global events are that you can register a handler anywhere in your application, no matter the type, but targeted events are only meant for mods, and it's the next topic.

# Registering targeted events (Intent Based)

This method of registering targeted events relays on the mod intents, which you can read more about on the [Mod Interface explanation](https://github.com/SanicBTW/Aether-Framework/wiki/Mod-Interface) page.

When creating a mod, you'll be able to specify the intents of it, for now it's used for this (targeted events), so to work with them, specify the intent you will use to dispatch any event, for example "LOAD_COMPLETE", the manifest would look like this:

```cs
// Mod
public ModManifest Manifest => new()
{
 Intents = ["LOAD_COMPLETE"]
};
```

now, with the intents provided inside your mod's manifest, the mod will be able to receive events of that intent, only if they're listening to those dispatches, of course:

```cs
// Mod
public void OnEnable()
{
 EventManager.Register<TargetedEvent>(EventRegistryType.TARGETED, handler, this);
}

private void handler(TargetedEvent ev) 
{
 // do something with the event
}
```

now once you are listening to the targeted event, you can dispatch that intent really easily:

```cs
// App
EventManager.TriggerEventByIntent(new TargetedEvent(this), "LOAD_COMPLETE");
```

boom! You have targeted events, although it's not really targeted when you think of only dispatching events to a specific mod but, since you cannot access the mods assembly or any type within, this is the safest and quickest way to dispatch a specific event.

Still if you're willing to know how to use real targeted events, check the next topic;

# Registering targeted events (Mod Based)

These are the real targeted events, for this you MUST have a saved instance of the mod you want to target (can be an IMod or something that already implements it).

To handle the mod, you just need to do the previous steps:

```cs
EventManager.Register<TargetedEvent>(EventRegistry.TARGETED, handler, this);
```

and then the dispatching is much easier:

```cs
IMod mod = ...;
EventManager.TriggerTargetedEvent(new TargetedEvent(mod));
```

this type of targetting makes it really specific to which mod to dispatch the event to, BUT that should be the real intention behind targeted events.

# Built-in events

Ok phew, now we chillin with the next few sections, let's talk about the built-in events of the framework, I tried my best to not have a lot of them to reduce the bloat as much as possible:

- [Hot Reload Cache Clear Event](https://github.com/SanicBTW/Aether-Framework/blob/master/AetherFramework/Events/HRCacheClearEvent.cs) (aka HRCacheClearEvent), this event is fired before .NET applies the new changes.
- [Hot Reload Update Application Event](https://github.com/SanicBTW/Aether-Framework/blob/master/AetherFramework/Events/HRUpdateApplicationEvent.cs) (aka HRUpdateApplicationEvent), this event is fired when the new changes were applied.
- [Class Overwritten Event](https://github.com/SanicBTW/Aether-Framework/blob/master/AetherFramework/Events/ClassOverwrittenEvent.cs), this event is fired when there was a successful class overwrite, passes the updated registry item, this event is available since 1.1.

# The end

Everything is covered up now! Go have fun with the framework and discover the limits of your creativity with it, there's a little bit more to cover up but it's redundant for the general usage of the framework, you'll be able to find it on the sidebar, the "Structure" section covers those up. 