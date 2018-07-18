* Game style:
  * Multiplayer LAN/online

* Idea:
  * Goal:
    * defend a planet from oncoming alien attacks for as long as possible
    * build a factory to produce defenses
  * Constraints:
    * each player get different skill sets
        * this allows them to get access to different resources, forcing teamwork
    * building happens on a spherical map (planet)
    * enemy waves become stronger as time goes on
  * Scoring:
    * time
    * enemy kills

* Lore:
  * This section is meant to design the incentive for players to play the levels
    * Basically answering the question: Why do I feel invested in solving this puzzle?
    * This isn't so much a puzzle game but a solution game, where there is a problem
        > Protect the planet
    * and the solution is up to the player
    * As designers, the goal is to come up with various tools the player can have access to and allow them to chose how they use them
  * Defending the planet
    * Players will be given a procedural planet on which there are various resources they can use to
      1. Construct a factory (extractors, combiners, logistics)
      2. Combine materials together to produce sub parts
      3. Combine sub parts together to produce defense mechanisms (walls, turrets)

* Rules:
  * Player-to-Game interactions:
    * Controls:
      1. Control a character 
         * Impersonation control
           * manually move character (Overcooked style)
           * camera looks at both character and center of the planet, moves with player
         * RTS style control
           * Order character to do something and use pathfinding
           * camera looks at center of the planet and can be panned around the planet
    * Actions:
      1. Building
         * blocks
           * can be used for maze building (if attacking units can land)
           * portals can be placed on block sides
         * belts moves mats / parts
           * is a block
           * uphill 
           * downhill
           * flat
         * converters
           * is a block
           * raw mats -> processed mats
           * processed mat(s) -> part / final product
         * connectors - mechanisms that connect belts are blocks of various shapes and sizes
           * splitters - splits a belt into even outputs
           * slides - moving items from a floor to lower floor (low cost, high volume, fast)
           * elevators - two way floor changer for fragile items (high cost, low volume, slow), must be triggered
           * portals - probably endgame option (very high cost, no volume, instant, must be placed on walls/blocks)
         * floors? - this might be 2.5D but we could consider floor layering
           * stairs - to connect floors (lowcost, high volume, average speed, single floor)
           * spiral stairs - (average cost, low volume, slow, multi floor)
           * elevators - (high cost, low volume, fast, multi floor)
           * portals - endgame (very high cost, no volume, instant, single floor, must be placed on blocks)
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
           * to be continued as the development takes place
