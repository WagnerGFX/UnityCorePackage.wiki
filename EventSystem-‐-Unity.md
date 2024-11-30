The event system uses Scriptable Objects to group UnityEvents.

Designed to be created and connected using the Editor and Inspector, minimizing the amount of code and giving more control for the designer.

# Plugin Classes

## BaseEventChannel
The Base Scriptable Object used to create event channels with specialized types. Each S.O. asset is treated as an isolated event type.

The class is split into 3 variants with different argument numbers:
- 0: for an anonymous event with no arguments.
- 1: to send either a value or the sender reference.
- 2: to send both value and the sender reference.

The events can be connected through the Inspector, but are also accessible from code, for dynamic connections during runtime.

They also have internal events for debugging purposes:
- OnEventRaised;
- OnEventRaisedWithNoListeners;
- OnEventSubscribed;
- OnEventUnsubscribed;
- OnEventListenersCleared.

## BaseEventListener
GameObject Component that will listen to a single event channel asset and propagate to any other component that is connected to it via Inspector.

Useful to reference only one event channel for a single Game Object, instead of one for each Component that needs it.
It also makes other Components passive and unaware of event channels, improving modularity.

# Debugging classes

## EventDebugUtilities
Can be attached to the BaseEventChannel classes, creating a debugger that can intercept all events and subscriptions.

## DebugExtensions
Extends common classes to build a debug info string.