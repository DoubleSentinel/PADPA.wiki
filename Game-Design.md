# General Design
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
    * As designers, the goal is to come up with various tools the player can have access to and allow them to choose how they use them
  * Defending the planet
    * Players will be given a procedural planet on which there are various resources they can use to
      1. Construct a factory (extractors, combiners, logistics)
      2. Combine materials together to produce sub parts
      3. Combine sub parts together to produce defense mechanisms (walls, turrets)

# Mechanics
* Controls:
  * manually move character (WASD) and movement on click
  * camera looks at both character and center of the planet, moves with player
* Actions:
  1. Building
     * blocks
         * can be used for maze building
     * belts moves mats / parts
	 * is a block
	 * flat
     * converters
	 * is a block
	 * raw mats -> processed mats
	 * processed mat(s) -> part / final product
     * connectors - mechanisms that connect belts are blocks of various shapes and sizes
	 * splitters - splits a belt into even outputs
	 * portals
  2. Character
     * pick up object
     * rotate object
     * drop/throw object
     * dash
     * jump
     * interact with blocks
* Factory (look at [this](https://drive.google.com/file/d/1NFjiedPFLluAYDokMMyBBpo0vCeW-lOp/view)) 