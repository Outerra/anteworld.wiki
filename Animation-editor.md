Animation editor is part of the Outerra editing tools. It is possible to create or edit animation graphs (*.graph), that are used by animation system to skin animate skeletal models. Editor also provides debugger, that can be attached to model at runtime to observe current state of graph.

### Animation graph
Graph is kind of state machine that is playing and blending animations. Main source of state changes are animation inputs that are fed from outside. Outputs from graph are animation events, that can be used to update code states or play some effects.

# Editor views
## Hierarchy
In this view, nodes can be added or removed, they can be connected via transitions or layered with mask.

## Node
This view shows properties of selected node for edit. Multiple node types are supported, list and detail about their functionality is listed below.

Every node has following properties:
* Name - name of node used in the Hierarchy view and in transition definitions
Events, Entry events, Exit events

### Simple Node
Used for simple animation playing, more then one animation can be defined, animation to play will be picked by weighted random.
* Time multiplier - used for speed up or slow down animation
* Loop - if true, animation will be played in loop
* List of animations
* * Animation - name of slot used
* * Weight - used for weighting probabilities of animation picking 

### State Machine Node
* Blend length - Duration of blending when switching from one state to another without transition
* Transitions
* Condition - Expression
* Selectable

### Blend 1D Node
Blending closest 2
Input, Animations with value

### Blend 2D Node
Blending closest 3
X Input1, Y Input, Animations with x value and y value

### Direct Blend Node
Blending all
Animations with input and min, max input value limitation

### Layers Node
Layer
Mask

### Null Node
Do nothing

### Input Node
Animation with input

## Slots
## Animations
## Inputs
## Constants
## Layers
## IK