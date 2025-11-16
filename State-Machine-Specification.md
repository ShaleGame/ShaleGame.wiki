The finite state machine (FSM) implementation in this project uses a StateMachine class. States of the StateMachine may be added as child nodes.

A state machine has a context node `StateMachine.Context` which is intended to be the node that the state machine is for (i.e. the node that delegates its process calls to the current state to handle the appropriate logic).

The context node must call `StateMachine.Initialize(this)`. Any process, physics, and input calls that the context node wishes to delegate to the current state must override the methods to call the corresponding method on StateMachine. For example, if the physics should be handled by the state machine, the context node should override `_PhysicsProcess(double delta)` to call `StateMachine.PhysicsProcess(delta)`.

# Example Usage

Here we have a character class, where we handle physics logic inside the same file with if-statements.

```cs
public partial class Character : CharacterBody2D
{
    private StateEnum _currentState;
    public override void _PhysicsProcess(double delta)
    {
        if (_currentState == StateEnum.SomeState)
        {
            // state-specific physics logic
        }
    }
}
```

Transforming the same behavior to a class-based state machine implementation:

```cs
// Character.cs
public partial class Character : CharacterBody2D
{
    CrossDimensions.States.StateMachine MyStateMachine { get; set; }

    public override void _PhysicsProcess(double delta)
    {
        MyStateMachine.PhysicsProcess(delta);
    }
}

// CharacterSomeState.cs
public partial class CharacterSomeState : State
{
    public override State PhysicsProcess(double delta)
    {
        // state-specific physics logic here
        return null; // null = don't transition to another state
    }
}
```

# Creating a state

States can implement/override the following lifecycle methods:

```cs
State Enter(State previousState);

void Exit(State nextState);

State Process(double delta);

State PhysicsProcess(double delta);

State Input(InputEvent @event);
```

You can subclass or extend the `State` and `StateMachine` classes to add more lifecycle methods or events, such as implementing a `Fire` method for a weapon for a dedicated weapon state machine.

## Important Note

The lifecycle methods you implement in `State` are *not* Godot's built-in (underscored) lifecycle methods such as `_Process`, `_PhysicsProcess`, and `_Input`. Instead, you are overriding the virtual methods defined in `CrossDimensions.States.State`.

| Purpose | Use this | ❌ Not this |
|----------|-----------|-------------|
| Process step | `State Process(double delta)` | `void _Process(double delta)` |
| Physics step | `State PhysicsProcess(double delta)` | `void _PhysicsProcess(double delta)` |
| Input handling | `State Input(InputEvent @event)` | `void _Input(InputEvent @event)` |

This distinction is important because:

- The state machine delegates its process, physics, and input calls to the current state
- The built-in Godot methods are always called, even if the state is inactive

```cs
public partial class MyState : State
{
    public override State Process(double delta)
    {
        // only runs if this state is ACTIVE
        return null;
    }

    public override void _Process(double delta)
    {
        // always runs, unless you disable node processing
    }
}
```

## State transitions

Each of the methods that return `State` can return `null` to indicate the state machine to *not* transition to another state. Returning a non-null value (a specific `State` node) will cause the state machine to transition to the specified state.

<img width="521" height="449" alt="image" src="https://github.com/user-attachments/assets/dc563748-57d9-4106-91a0-3998978df240" />

### Returning a state from `Enter()`

A common problem when having to implement the logic and conditions is knowing that you must exit out of a state, but not knowing exactly which state you should transition to.

For example, a `CharacterAirState` will detect that the character has just landed, and therefore the state must exit. The question becomes: *what state do I transition to?* The air state could transition to an idle state or a move state, but determining which requires more if-statements and conditions. As you add more states, this may become difficult to scale. In the end, you end up with another tangled mess of if-statements, which is repeated for each state with similar transition logic. This would defeat the purpose of using a state machine.

A useful pattern that can solve this issue is creating a "proxy" state that decides the next state upon entry. This state's `Enter` method can be overridden to perform the logic that determines which state to transition to.

For example, if a `CharacterAirState` wants to exit after the character is detected to have landed, the character can transition to an idle state, which will check if the player is moving to transition to the move state. This eliminates the need for the air state to check if the player is holding a movement key or not.


***

Instead of:

```cs
// in CharacterAirState.cs
public override State PhysicsProcess(double delta)
{
    // ...
    if (Character.IsOnGround())
    {
        if (Character.Controller.IsMoving)
        {
            return MoveState;
        }
        return IdleState;
    }
    return null;
}
```

Do:


```cs
// in CharacterAirState.cs
public override State PhysicsProcess(double delta)
{
    // ...
    if (Character.IsOnGround())
    {
        // Now I don't care whether or not the character is moving now,
        // since that logic is handled by the idle state.
        // I only handle this class's exit condition.
        return IdleState;
    }
    return null;
}

// in CharacterIdleState.cs
public override State Enter(State previousState)
{
    if (Character.Controller.IsMoving)
    {
        return MoveState;
    }
    return null;
}
```

# SequencedState

A `SequencedState` is a class that allows you to define multiple smaller behaviors as individual sub-states and execute them in sequence. This does _not_ mean that each state transitions to the next. Instead, whenever the `SequencedState` receives a process, physics, or input call, it will delegate that call to each of its children in order.

For example, consider a movement system for a character.

There are common behaviors that many of the states use. For example, an air state and ground state should both move the player in their desired direction. Instead of duplicating the same logic for both classes or having to deal with inheritance, we can use a `SequencedState` to combine shared behaviors.

For example, both the air and ground states could include a shared "move player" sub-state. Here is how we might decompose the states into reusable behaviors:

```
Character
└── MovementStateMachine (StateMachine.cs)
    ├── Idle (IdleState.cs)
    ├── MoveSequence (SequencedState.cs)
    │   ├── Move (move.gd)
    │   └── Check if grounded (GroundedTransition.cs)
    └── AirSequence (SequencedState.cs)
        ├── Move (move.gd)
        ├── Fall (fall.gd)
        └── Check if grounded (GroundedTransition.cs)
```

This allows us to define the movement behavior in one sub-state and decouple the transition logic into their own individual sub-states.

## Using SequencedState to define state behavior in GDScript

`SequencedState` also allows you to define states in GDScript, as shown in the previous figure. To do so, create a new script in GDScript that optionally implements any of the following methods:

```gdscript
func enter(owner: Node) -> Node
func exit(owner: Node) -> void
func process(delta: float) -> Node
func physics_process(delta: float) -> Node
func input(event: InputEvent) -> Node
```

If the method is not defined, the `SequencedState` will not attempt to call them.

Note that although these methods return `Node`, they must be of type `State` to actually transition to a state.

If the method returns a `State` node, the `SequencedState` will:

1. Trigger a transition to that state
2. Skip the remaining sub-states in the sequence