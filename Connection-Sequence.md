Goal: When I place or update an item in the world, it's ghosted in that you can preview it but it's not actually there until a Human constructs it.  If the item previously existed, it continues to work until construction begins.  Once complete the final model is shown and machines turn on.

An example sequence for connections and 'ghost' objects.

* Button: Select 'Belt' to place
* PlacementController: Clone Belt
* Belt: Create Ghost model & BeltLine
* PlacementController: Update the Ghost transform
* GameObjectNodes: Clear then rebuild connections
* Node: Update state
* Belt: Update model
* Human: Start construction
* GameObject: Clear 'real' connections (via GameObjectNodes, then to Node state)
* Belt: Update model for construction
* Human: Complete construction
* GameObject: Destroy construction and ghost models
* GameObject: Clone's transform
* Nodes: Clear then rebuild connections
* Node: Update state
* GameObject: Update model (final state)

