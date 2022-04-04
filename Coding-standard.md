# Coding standard guide

(wip)

This guide aims to explain the coding standards that I as the lead developer expect. Consistent coding style is important to ensure that your code is readable by anyone in the project, and makes maintenance of the code far easier, as well as making errors easier to track down.

## First and foremost...

...use `clang-format` with its default settings. It typically does a great job at formatting your code to comply with almost all that this document presents.

You may download `clang-format` and other LLVM clang tools [here](https://llvm.org/builds/)

## Indentation

Indent your code with two spaces (`  `). Do not use the tab character (`\t`).

**Good**

```c
int main() {
  if (something()) {
    do_something_useful();
  }

  return 0;
}
```

**Bad**

```c
int main() {
	if (something()) {
		do_something_useful();
	}

	return 0;
}
```

## Comments

Use C-style comments (`/* comment */`), do not use C++ comments (`// comment`)

**Good**

```c
/* Some comment */
...
```

**Bad**

```c
// Some comment
...
```

Comment must be on its own line. Do not put the comment on a line with code.

**Good**

```c
/* Comment */
some_code();
```

**Bad**

```c
some_code(); /* Comment */
```

## Naming convention

### Variable names

Always name variables something useful. Ideally the variable should be a brief description of what it's supposed to do.

**Good**

```c
float velocity = 1.0f;
float mass = 10.0f;
float momentum = velocity * mass;
```

**Bad**

```c
float a = 1.0f;
float b = 10.0f;
float c = a * b;
```

### Variable name style

The goal of a consistent variable name style is to always be able to tell what kind of a thing each variable or identifier (name) is simply by looking at its name. This significantly speeds up the development process as you no longer need to rely on your IDE to tell you what you're looking at. The style we'll be using is inspired by [the style of the Ruby programming language](https://rubystyle.guide).

Please always use `snake_case` for local (scoped) variable names and function argument names. Use `SCREAMING_SNAKE_CASE` for globals and `#define`'d constants.

**Good**

```c
#define PLAYER_FRICTION 0.99f;
...
float calculate_momentum(float player_velocity, float player_mass) {
  float momentum = player_velocity * player_mass;

  return momentum * PLAYER_FRICTION;
}
```

**Bad**

```c
#define PlayerFriction = 0.99f;

float calculateMomentum(float PlayerVelocity, float playerMass) {
  float MOMENTUM = PlayerVelocity * playerMass;

  return MOMENTUM * PlayerFriction;
}
```

### Function name style

Function names should always use `snake_case`.

**Good**

```c
int function_name() { }
int do_something_useful() { }
int player_kill(Player *player) { }
```

**Bad**

```c
int functionName() { }
int DoSomethingUseful() { }
int PLAYERKILL(Player *player) { }
```

### Struct and class name style

Structs and classes should always use `CamelCase`.

**Good**

```c
typedef struct Player {
  ...
} Player;
```
```cpp
class PlayerData {
  ...
};
```

**Bad**

```c
typedef struct player {
  ...
} player;
```
```cpp
class playerData {
  ...
};
```
