# Session of 10-11/02/2018
## Matt
- The core - the main thing the player is protecting
    - GameObject created, no scripting
- Enemy
    - Motion: "Leash" mechanism sets the maximum distance (as a floating point number) from its target (which is a public property) it will go before turning back. Since it's public it can be accessed and changed from anywhere. Target is also public and it's any GameObject on the scene. As the name say, it's the target. The Enemy will zoom on it's target from where he spawns, keep going forward until it reaches the Leash value and then turn back and repeat.
    - It also has MaxHealth, Regen, _CurrentHealth. All those 3 are quite easy to understand. There is a public Method to get the CurrentHealth --  GetCurrentHealth, otherwise that value can only be changed from the TakeDamages(int dmg) or HealDamages(int dmg). TakeDamages checks after the damages are applied if its health goes is equal or less than 0, if it does, it calls a public method called Kill() which destroys the GameObject. HealDamages checks that the Health can't go above the maximum value.
    - TODO
        - TakeDamages and HealDamages should only receive positive values, should add a Mathf.Abs in it just to be sure.
Implement DealDamages method. This has to be discussed if it attacks everything in range or only the core or whatever.
- Convertor base prefab
    - This is pure shit. This script was my warmup script so the quality is very low.
Offset parameter is where the Convertor will dump the stuff it converted. Vector .
Slots is the number of components it needs to craft something.
    - InputList is a List of all the components he already received. Shouldn't be public, but hey, I guess I was drunk.
    - Recipes is a List<List<String> where it will store all the recipes it can craft. This needs to be discussed.
    - PossibleOutputs is a List of GameObjects that will store all the prefabs it can output.
ScrapPrefab shouldn't exist since it's gonna be on the PossibleOutputs List.
    - PossibleOutputsIndexes is me not knowing C# and hacking some shit in that needs to be redone. On the bright side now I know how.
    - Methods
        - CheckRecipes checks when the slots are full if it can craft one of the recipes it knows. If it can't, it will spawn a scrap, otherwise it will spawn the results.
        - StoreInput should be called when we want to store a component in the Convertor. It destroys that component and add an entry to its InputList.
        - ConvertThis gets the right prefab to spawn when a recipe is done. Empties InputList.
ScrapThis spawns a scraps and empties the InputList.

## Gabriel (the intergalactic party pooper)
- Spawner
    - Will spawn resources infront of it on keypress this needs to be changed to a world interaction (probably a tickrate)
- Resources
    - Created some prefabs for the 4 basic resources present in the draw.io diagram
    - These resources contain the Carryable script which replaces the old carryable interface
## Martin
- Player Movement:
    - The movement is induced by force vectors and are linked to virtual buttons which are configurable via the Input Manager interface on Unity.
    - The different players have the same name but a different number, which is associated to a player ID.
       -  this is subject to change
- Player actions:
    - Carryable and Interactable objects are triggered by the same keypress for now
- Portal
    - Structure: Teleportation collider cube
    - Portals have an active collider that encompasses it as a whole. Whenever anything enters the collider, the portal verifies that the intruder is Transportable. If that's the case, it sends it at `buddy.position + buddy.transform.forward*distance_multiplier` (if it doesn't, it should -- Karim, 2018)
    - Buddy determination:
        - Case 1 : Both Portal know each other when they're created
            - Portal A and Portal B are placed at the beginning of the level. Portal A has Portal B as a buddy and vice versa.
            - When they are created, they will check if they've a buddy, and if that buddy has a buddy. Since they both do, it stops there. They're already linked.
        - Case 2: Only the second placed portal know his buddy
            - Portal A is placed first and has no buddy.
            - Portal B is placed second and has Portal A as a buddy.
            - When Portal A is placed, it sees that he has no buddy and does nothing.
            - When Portal B is placed, it sees that his buddy is A and that A has no buddy, it links A to himself
        - Case 3: Placing a portal that has no buddy while there is another portal with no buddy on the level
            - Portal A has no buddy, it does nothing when it is placed.
            - Portal C has no buddy, it does nothing when it is placed.
            - Portal B has Portal A as a buddy. Case 2 occur when Portal B is placed and we don't care about Portal C.
        - Case 4: Placing multiple portals all linked to the same portal that might have no buddy
            - What if we put multiple portals all linked to A that has no buddy ? Well the first one to link himself to A will receive the objects from A, and A will receive the objects from all the portals. But it can only occur if we want all those to link themselves to A.
        - Case 5: What if we put Portal A linked to B, Portal B linked to C, Portal C linked to A, all created at the same time ?
            - Transportables entering A will exit at B, Transportables entering B will exit at C and Transportables entering C will exit at A.

    - Possible/Necessary Improvement:
        - Tweaking the values to drop the object right after the portal, not 5 meters away
        - Applying two thin colliders rather than one big, to deal with both entrances of the portal.
        - Make portals themselves Carryable so that players can take them wherever they please.
        - Tweak the size and work with the belts to make a smooth transition between portals. Now, it's kinda brutal.

## Karim
- Belts
    - The prefab is a 1x1x1 cube with a 1x1x1 blocking collider as well as a 1x2x1 trigger collider box
    - Scripting:
        - `Belt.OnTriggerStay()` should check if the object is transportable (it doesn't yet but for testing purposes and since i didn't have access to the resources yet i didn't implement this line but it takes a jiffy to do)
        - Transportable resources get moved in the forward direction with `resource.MovePosition(resource.position + this.transform.forward * Speed * Time.deltaTime);`
    - Issues and suggestions:
        - This method works fine if the belts are in a straight line but once a belt is placed at 90° of another belt, the second belt begins to move the object that's still on the first before it has entirely exited it which causes the resource to move in a diagonal instead of the Factorio movement style (which if you look closely actually arcs them around a corner but this is a detail)
        - Proposed solutions would be to use `resource.addForce()` instead but doing this requires a lot of testing to find the perfect force to avoid resources flying out of the belts when arriving in corners. Also, this method brings in its own set of problems: the throughput of a belt will be irregular due to the erratic nature of physics based movement which is probably something we don't want in a resource management game.. unless it is something we want TBD
        - Another solution would be to switch over to physics materials which is something i've never done but that could actually simulate a real conveyor belt
## Quentin
- Carryable Objects:
    - Items can be carried by the player. He can pick an item up using left click if he has a carryable item in front of him.
    - For now, the item must implement the ICarryable interface (because too much OOP and not enough unity).
    - In the future, there'll be a Carryable.cs script that just needs to be attached to any GameObject to make it carryable.
    
- Player
    - Gave players a face and hair, they still need arms tho.  
- Interfaces
    - ICarryable and ITransportable interfaces have been made. ICarryable has been implemented by me. Both are obsolete.
- WIP
    - Turrets
        - Turrets look at enemies automatically.
        - For now, turrets track GameObjects having a script implementing ITurretTrackable but that'll change when an abstract base class for enemies is written.