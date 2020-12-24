# Disease Design

* How will the disease spread?
    * Coughing, checks larger circle. Smaller circle for incidental infection. Uses distance checks to determine chance of infection.
    * Interactable objects can check Player (not NPC) for infection. Positive check -> germs left on the object.
    * Players will check if they are infecting others (NPCs & Players)
    * NPCs cannot infect each other.
    * "Disease level" that progresses over time, connected to # of infected players and NPCs.
        * Visible to all players.

* How will the disease be represented?
    * Different disease levels.
        * 0 = no contact w/ disease.
        * Higher level = more infection.
    * Chance to progress from lower to higher levels as time goes on.
    * At low levels, washing hands has a chance to reduce disease level.
    * At higher levels, symptoms progress. 


* How are symptoms expressed?
    * Move speed reduced over time
    * Water levels go down faster?
    * Coughing when highly symptomatic
    * Vision reduced/zoomed in
        * Alt: Have darkness around the edges of screen that close in.
    * Some visual indicator of sickness at higher levels
        * Nausea expressed through skin turning green, vomiting
        * Confusion: Random sprites (For later, maybe)


* Masks
    * Inventory item
    * Deteriorate over time
    * Reduce infection rate (incoming or outgoing)
    * Pick them up from home (randomly assigned homes/spawn points.)
        * Limited number at home.


# Food & Water

* Meters, go down over time.
* When a meter is low, indicator of where it goes.
* Food & water exist as inventory objects. Can be carried.
* When out of food or water, collapse and need other players to bring you food or water. After some amount of time, you die and everyone loses
* Multiple types of food for later. Different levels of replenishing.



# Items in general

* Can drop items for others to pick them up.
* Can select items from inventory to drop/use/etc.
* No stacking of items.
* Can have multiple of the same item in inventory.
* Item types
    * Food
    * Masks
    * Water
    * Disinfecting wipes


# Win/Loss conditions
* Win:
    * Complete all the tasks

* Lose:
    * Any player dies
    * Infection level gets too high