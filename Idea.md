* Game style:
  * 4p+ couch coop / online game

* Idea:
  * Goal:
    * build a or multiple product(s) - work together to construct a whole
  * Constraints:
    * each player get different resources
    * each player get different part blueprints
    * each player is physically separated from other players
    * must provide missing ressources to other players that need them
  * Scoring:
    * efficiency scoring - time attack - throughput requirements?

* Lore:
  * This section is meant to design the incentive for players to play the levels
    * Basically answering the question: Why do I feel invested in solving this puzzle?
    * If the puzzles are complex enough and approach the golden goal of a couch coop:
      > Easy to play, hard to master
    * then this section isn't necessary and belongs in the Nice-to-Have section
  * Keep in mind that lore has to be intertwined into game-play
    1. The first idea would be to have to defend the Citadel
       * A unit count cap would be introduced as a main constraint for this game play style
       * Units will rotate on a railing on the outside wall of the Citadel
       * These units will defend from waves of AI attacks
         1. Attacking units
            * attacking units are known in advance (probably at the level selection)
            * attacking units attack timings and paths are constant 
              * not known in advance but pushes players to retry levels because they would change their setup to adapt to the constants
              * this mechanism would introduce the incentive of _die and retry_
         2. Defensive units
            * have health, range, attack style, target preferences, rotation speeds, etc.
            * when destroyed can be replaced by a cycle of production
       * This game mode would most probably require a phase system
         * construction phase (where players construct their assembly lines to produce the defensive units)
         * test phase (where players can try out their production setup without enemies attacking)
           * this phase is individual to each player so that they don't have to bother other players to test their setup
           * other players can choose to start a test phase at the same time as another player for synergy testing
         * defensive phase (where attack waves start and assembly lines are activated)
           * this phase has to be manually triggered by all players (some kind of _readycheck_)
       * Win/Loss conditions:
         1. If the Citadel is destroyed the level ends and must be replayed
         2. If all attacking units are destroyed the level ends with a victory
            * Still need to figure out scoring
         3. Ran out of ideas for now but the jist is the two previous ideas; 
            * we need to decide if attacking units can destroy production lines
              * if that's the case we can introduce a Loss condition when the unit/time rate goes below a fixed requirement (with some flexibility) known in advance
              * this additional condition could be a difficulty modifier

* Rules:
  * Player-to-Game interactions:
    * Controls:
      * Top-down / slanted 2.5D view
      1. Click & drag
         * problem with this is it can't be a couch coop - how do you multi keyboard/mouse even?
           * can we get an easy way to implement this with controllers?
           * should look into tile-based construction
         * hotkeys?
      2. Control a character 
         * Impersonation control
           * manually move character (Overcooked style)
           * QA-wheel (D-pad?) to select an action (see actions section)
           * HUD on mobile device?
             * pro: avoid convolution on the game screen
             * con: got to look away from screen, might have to repace game if this becomes a thing
             * have an android / iphone app to connect to the game and handle HUD
             * show information about resources and requests
             * select a blueprint for in-game construction
             * create / cancel requests
         * RTS style control
           * Order character to do something and use pathfinding
    * Actions:
      1. Building
         * blocks
           * can be used for maze building (if attacking units can enter the citadel - tower defense)
           * portals can be placed on block sides
         * belts moves mats / parts
           * uphill 
           * downhill
           * flat
           * connect to global / interface belts (for player exchanges)
         * converters
           * raw mats -> processed mats
           * processed mat(s) -> part / final product
         * connectors - mechanisms that connect belts
           * splitters - splits a belt into even outputs
           * slides - moving items from a floor to lower floor (low cost, high volume, fast)
           * elevators - two way floor changer for fragile items (high cost, low volume, slow), must be triggered
           * portals - probably endgame option (very high cost, no volume, instant, must be placed on walls/blocks)
         * floors? - this might be 2.5D but we could consider floor layering
           * maybe players don't build floors but are there or not by level design
           * stairs - to connect floors (lowcost, high volume, average speed, single floor)
           * spiral stairs - (average cost, low volume, slow, multi floor)
           * elevators - (high cost, low volume, fast, multifloor)
           * portals - endgame (very high cost, no volume, instant, single floor, must be placed on walls/blocks)
      2. Requests
         * players can generate request for mats / parts
           * with number requirement
           * with continuous requirement
         * cancel / edit request
      3. Misc
         * pick up object
         * rotate object
         * drop object
         * throw object?
         * dash
           * jump / vault?
         * interact with blocks
           * call elevator
           * connect portals
           * collect resources injected by other players
           * to be completed
  * Player-to-Player interactions:
    * players can send ressources / built parts to neighbors
      * potential feature: powerups / challenges
    * players can create requests to global / specific players for parts
      * probably limit the number of requests per player
        * maybe have this be a level design choice?
      * reward TBD once scoring has been established
      * completion
        * when requesting player picks up the requested items give reward to provider(s)
        * for each mat / part collected by continuous requirement requester, reward provider(s)
