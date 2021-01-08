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

---

# Role Design
* **Questions to answer**
    * **What is a role supposed to be?**
        * Each role should have different tasks and some unique, identifying capability that makes it best suited to complete those tasks.
    * **What will the roles be?**
        * *Post Officer*
            * Desired outcome: Prevent players from going out when they don't need to.
            * Capabilities:
                * Send truck/drone/courier(s) (1-2) to deliver things around town separate from you.
                * Expanded inventory. 5 slots rather than 3 (numbers not exact).
        * *Doctor*
            * Desired outcome: Sick people can come back into the game.
            * Context:
                * When someone thinks they're sick, they can go to the hospital to recover.
                * If they get tested (which the doctor can do), they can see some representation of their infection level, which will eventually reduce once they recover.
                * The doctor can speed up delviery by adminserting aid.
            * Capabilities:
                * Can test players for disease.
                * While at hospital diseased players recover more quickly.
                * Masks offer more protection for the doctor to account for more exposure to sickness.
        * *Mayor*
            * Desired outcome: Give players stuff to do while sick or avoiding risks at home, provide information 
            * Capabilities: 
                * Discount on purchases
                * Priority for testing
                * Population/disease tracking
                    * 
        * *Plumber/Handyman/Engineer*
            * Desired outcome: Players must interact and coordinate with each other to complete tasks.
            * Task stuff for context
                * Task curios can break down. Engineer must fix them in order to allow people to complete the tasks.
            * Capabilities:
                * No passive ability as it stands. May think of one later.
        * *Shopkeeper/Food Seller*
            * Desired outcome: Require players to move to where other players could be, encouraging interaction.
            * Capabilities:
                * Task performance has a bearing on the store's stock. Good performance -> more/better food. Bad performance -> less/worse food.
        * *Farmer*
            * Desired outcome: 
            * Capabilities:
                * 
        * *Taxi Driver (Or some other transportation person)*
            * Desired Outcome: Players can travel between two points quickly and with little risk of infection.
            * Capabilities:
                * Driving is faster than walking. Teleportation (?).
                * Transportation brings the driver & one other.
                * Transportation has an inventory, allowing for fewer trips between places. Only a passenger can put stuff in the trunk (to keep the driver from acting like the post officer).
        * Philanthropist
            * 
        * Jack of All Trades
            * 
        * Mad Scientist
            * Desired Outcome:
            * Capabilities:
                * Weird stuff/fast travel
                * Miscelaneous stuff that we can't place
    * **What will each role do?**
        * Role specific tasks vs roles just giving bonuses to some tasks?
    * **How will we manage distribution of roles? First come first serve? Ranked preferences? etc.**
        * 
    * **What are the minimum & maximum number of players? How will that interact with role design & distribution?**
        * Some tasks will be mandatory, and as such a minimum number of players is required. This number is equal to the number of mandatory roles.
        * As you add more players, more roles become available.
    * **How many tasks will there be?**




# Task Design
* Questions to answer
    * What will each role do?
        * Role specific tasks vs roles just giving bonuses to some tasks?


## Common Tasks
* Buy and eat x amount of food
* Drink x amount of water from home supply
* Get tested by doctor
* Change masks once every three minutes
* Watch mayor's public service messages
* Order supplies online (from home)

## Individual Tasks
* Post Officer
    * Dinder dash-style deliveries
    * Send delivery trucks to bring stuff around town
* Doctor
    * Test players
    * Give sick players medicine to boost their recovery time
* Mayor
    * Make inspirational MS Paint messages for players
    * Update current occupancy signs and disease level in area signs
* Engineer
    * Repair sewage pipes
    * Repair electric fuse box
* Shopkeeper
    * Prepare food Overcooked style
    * Sell supplies online and in person
    * Give supplies ordered online to post officer
* Farmer
    * Plant, water, and harvest crops
* Taxi Driver
    * Drive people around who lack the inventory space to carry all they need to
* Philanthropist
    * 
* Mad Scientist
    * 

## Duo Tasks


## Event Tasks

## Art Design
* Mail truck spritesheet
* Taxi spritesheet
* Farm supplies and items


# Places

## Hospital

## Home
* House determined by role. Doctor lives near hospital, farmer lives near farm, shopkeeper lives near shop, etc.
* People go home when they don't have tasks to do. No risk of infection.
* Players can only go into their own homes.
* Should be things to do at home .