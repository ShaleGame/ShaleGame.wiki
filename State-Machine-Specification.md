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

# State Sequencing

All `State` nodes now function as *sequenced states* by default.

A `State` may define its own behavior **and** have child `State`s. When a state receives a `process`, `physics_process`, or `input` call, it will:

1. Run its own logic
2. Delegate the same call to each of its child states **in order**

This allows complex behavior to be composed out of smaller, reusable sub-states without introducing a separate `SequencedState` abstraction.

> Child states do **not** represent transitions to one another. They are simply executed sequentially as part of the parent state's behavior.

---

## Motivation

Many states share common behavior. For example, both a grounded state and an air state may need to:
- Move the character based on input
- Apply gravity or friction
- Check whether a transition condition is met

Instead of duplicating logic or relying on inheritance, states can now be decomposed into **reusable child states** that are executed in sequence.

---

## Example: Character Movement

Consider a movement system for a character:

```
Character
└── MovementStateMachine (StateMachine.cs)
    ├── Idle (IdleState.cs)
    ├── Grounded (GroundedState.cs)
    │   ├── Move (MoveState.gd)
    │   └── CheckIfAirborne (AirTransition.cs)
    └── Air (AirState.cs)
        ├── Move (MoveState.gd)
        ├── Fall (FallState.gd)
        └── CheckIfGrounded (GroundedTransition.cs)
```

In this structure:

- `MoveState` defines horizontal movement and can be reused anywhere
- Transition logic (e.g. “check if grounded”) is isolated into its own state
- Parent states (`Grounded`, `Air`) can still contain their own logic while delegating shared behavior to children

---

## Execution Order

When a parent `State` receives a callback:

1. The parent state’s method is called
2. Each child state receives the same callback, in tree order
3. If a transition occurs, remaining child states are skipped

This applies to:
- `enter`
- `exit`
- `process`
- `physics_process`
- `input`

---

## Defining States in GDScript

States can be implemented in GDScript by optionally defining any of the following methods:

```gdscript
func enter(owner: Node) -> Node
func exit(owner: Node) -> void
func process(delta: float) -> Node
func physics_process(delta: float) -> Node
func input(event: InputEvent) -> Node
```

If a method is not defined, it is simply skipped.

### Transitions

Although these methods return `Node`, **only nodes of type `State` will trigger a transition**.

If a method returns a `State`:

1. The state machine immediately transitions to that state
2. Remaining child states in the current sequence are not executed

This allows child states to act as guards, transitions, or conditional logic without tightly coupling them to the parent.

---

## Summary

- There is no longer a separate `SequencedState`
- Every `State` can contain child states and execute them sequentially
- Parent states run their own logic *before* their children
- Child states enable behavior composition and reuse
- Any state can trigger a transition and short-circuit the remaining sequence