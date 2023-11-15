TODO

### Table of behavior in different configurations

| positions | centering  | | single button | +/- button | togglable | event | draggable |
|-|-|-|:-:|:-:|:-:|:-:|:-:|
||
| **0** | **no** || no | no | no | value change | yes |
| **1** | **no** || yes | no | yes | key down | no |
| **2** | **no** || yes | yes | yes | key up / value change | yes |
| **3+** | **no** || yes | yes | yes | key up / value change | yes |
| **0** | **yes** || no | no | no | value change | yes |
| **1** | **yes** || yes | no | yes | key down | no |
| **2** | **yes** || yes | yes | yes | key down and up / value change | yes |
| **3+** | **yes** || no | yes | no | key up / value change | yes |

- single button: can be action controlled by single button binding
- +/- button: can be action controlled by two + and - buttons
- togglable
- event: in what situation is handler (function callback) called
- draggable: can be action controlled by dragging in cockpit