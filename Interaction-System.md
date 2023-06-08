This page describes the interaction system which will handle player interactions. Firstly the components of the base interaction system as it exists now will be described, followed by information on how to extend the interaction system further in different ways.

![Screenshot 2023-06-07 214721](https://github.com/Cyndakwil/Metroidvania20/assets/35475826/1cf656c7-c434-4e94-8f93-03daaf8dbd9f)

# Base Components

## InteractionZone
An InteractionZone is a component that delineates the region in which an interaction can be performed. It does so via the public field `_triggerZone` which is simply a 2D Collider. When set as a trigger, this collider will call the methods `InteractionZone::OnTriggerEnter2D` and `InteractionZone::OnTriggerExit2D` when the player (or other object with a PlayerInteractionHandler) overlaps with the collider. Being within an InteractionZone adds all interactions tied to that zone to the overlapping player's available interactions. An InteractionZone can also own multiple InteractionLocks which are described below.

## InteractionLock
An InteractionLock is a component that is owned by an InteractionZone and in turn can own multiple InteractionDefinitions. Its purpose is to only allow a single owned interaction to be used at one time. If you have two interactions, say A and B, that you would like to be mutually exclusive, it suffices to create an InteractionLock and add both A and B under the public `_interactions` field. When an interaction is performed, it sets the corresponding InteractionLock to be unusable, meaning all other interactions under that lock are blocked from being performed.

## InteractionDefinition
A component that describes the behaviour of an interaction. It is owned by an InteractionLock and has public (tunable) fields as follows:
* `_inputType`: An `InputActionReference` that sets the input key that causes the interaction to be performed.
* `_overrideableInteractions`: A list of InteractionDefinitions that specified which interactions are allowed to override this interaction.

When an InteractionDefinition's `_inputType` is activated, `InteractionDefinition::OnInteractionInputPerformed` is called. This then sets the player's current active interaction to itself and begins the interaction by calling `InteractionDefinition::OnInteractionEnterStart` to allow instantaneous interactions to be performed without latency.

There are 3 stages (9 functions) that are able to be called during the course of an interaction: the Enter, Update, and Exit stages. Each stage has a Start, Tick, and End sub-phase with its own method. By setting the public fields `_enterLength`, `_updateLength`, and `_exitLength`, you can choose how long each Tick phase will run for. If one of these fields is 0, the tick function will be skipped and only the Start and End functions will be called. For example, if an InteractionDefinition has `_enterLength=0.5`, `_updateLength=1`, and `_exitLength=0`, it will first call the Enter Start function. It will then call Enter Tick using the FixedUpdate loop for 0.5 seconds, and then the Enter End function. Next, it calls Update Start, ticks with Update Tick for 1 second, and afterwards calls Update End. Finally, it calls Exit Start followed by Exit End. Notice that the Exit Tick function is skipped due to the stage length being set to 0.

## PlayerInteractionHandler
A PlayerInteractionHandler is a manager for interactions that are available to the player. Working with InteractionZones in the environment, it adds InteractionDefinitions to its `_availableInteractions` list. These can then be moved to `_possibleInteractions` based on per-interaction criteria. From there, an input key activated on a "possible interaction" causes it to be performed. The PlayerInteractionHandler manages the transition of the interaction stages as well.

# How to Create Custom Interaction Behaviour
1. Create a new class that extends InteractionDefinition.
2. Set its public fields as needed.
3. Within the C# file, extend the 9 virtual functions that handle the stage behaviour. This will change what happens when the interaction is performed.
4. Extend the virtual `IsInteractionPossible` function. This allows you to set custom criteria to enable/disable an interaction, e.g. enable double jump only when the player is in the air. You will need to call `Super::IsInteractionPossible` on this because there is some logic in the superclass to handle the overrideable interactions.

**DO NOT** change the base InteractionDefinition class unless you are adding functionality that needs to be applied to all interactions. If this is the case, it should be ran by Rohan before changing the base class.

# Limitations
* Currently, the public field `InteractionDefinition::_canMoveDuringInteraction` does nothing. This needs to be tied to the movement system to work correctly.
* If two interactions that use the same input are both possible and activated at the same time, they will both be performed which is unintended behaviour. Based on necessity, logic should be added to select the higher priority interaction.
* An Interactable component may need to be added in the future to interactable GameObjects to be able to manage larger numbers of InteractionZones, potentially allow for self-interactions, and to follow the Single Responsibility Principle.