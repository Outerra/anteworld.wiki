This page describes design of default outerra character controller implementation.

Implementation of character can be separated to 4 parts.
1. Charob Implementation
2. Animation Graph
3. Character Controller
4. Mind Controller

## 1. Charob Implementation
This part is primary responsible for gluing all other parts together. It initializes character controller with instance of animation graph, mind controller and all input handlers. It's main purpose is process inputs from player, simulate both controllers and feed resulting movements and rotations to engine.

## 2. Animation Graph
[Info about graphs here](https://github.com/Outerra/anteworld/wiki/Animation-editor#animation-graph)


## 3. Character Controller

## 4. Mind Controller 👽