# Tile-World

An agent-based simulation written in Haskell, comparing two designs of cleaning robot in a changing environment. Built for the Simulation and Declarative Programming courses at the Universidad de La Habana (2022).

The full report (in Spanish) is in [Tile World.pdf](Tile%20World.pdf). The original Spanish write-up, including the result tables for both models, is in [README.es.md](README.es.md).

## The problem

An N × M grid contains obstacles, dirt, children, a playpen and house robots. Children move at random, push obstacles and leave dirt behind. Every *t* turns the environment is also reshuffled at random. The robots have to keep the grid clean by cleaning dirt and carrying children back to the playpen.

## Agent models

- **Reactive robot (`ReactiveRobot.hs`):** decides every turn based on what is closest, a child or dirt. It drops a child if the path to the playpen is blocked, and ignores the random changes.
- **Goal-driven robot (`StateRobot.hs`):** commits to a target until it is reached or becomes impossible. It only picks up a child if it can deliver them to the playpen before the next random change.

## Implementation notes

- Pure functions throughout. Only the main loop and the code that uses randomness run in `IO`.
- Children, robots and the environment live in separate modules (`ChildMovements.hs`, `RobotMovements.hs`, `Distances.hs`, `Moves.hs`, …).
- The experiments use a 20 × 20 grid with 60 obstacles and two robots, varying the number of children and the reshuffle interval. They measure the peak percentage of dirt and the number of turns needed to clean the grid.

## Running it

The entry point is `Main.hs`. Simulation parameters are set in `Configuration.hs`.
