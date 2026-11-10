In Outerra, keys are not written directly in the script. Instead there are 2 separate parts:

- a **config file** that gives an action a name and a key, for example "the action `open_menu` is the key P"
- a **script** (a game script or a vehicle script) that says what happens when that action is used, for example "open the menu"

This way the key and the code stay separate. The script only knows the action name, not the key. One action can also have more than one key, or a joystick button or axis.

On this page you will see how to add your own keys to a mod.

**What is on this page:**

- [Section 1](#1-how-it-works): how it works
- [Section 2](#2-the-config-file): the config file
- [Section 3](#3-events-keys-that-do-something-once): events, keys that do something once
- [Section 4](#4-values-keys-that-change-a-value): values, keys that change a value
- [Section 5](#5-common-problems): common problems

---

## 1. How it works

1. In your mod you create a config file with your actions. Every action has a name and one or more keys.
2. In a script you register a function for that action name.
3. When the player uses the key, Outerra calls your function.

The full name of an action has 3 parts:

```
ot / player / open_menu
 |      |         |
 |      |         action name
 |      group name
 config file name (ot.cfg)
```

You use this full name in the script. If one part is different, the function is never called.

There are 2 kinds of actions:

- **Events:** something happens one time when the key is pressed, for example "open the menu".
- **Values:** the action has a number, by default between -1 and 1. While the key is held, the number changes, for example the throttle of a vehicle goes up. If the action is on a joystick axis, the number is the axis position.

The script decides which kind it uses.

---
