Welcome to **Gold**!
This page is intended as an introduction to Gold, presenting examples about the different features of the language


***
## Introduction
Gold is Domain Specific Language (DSL) intended for the mathematical definition of graph structures like automata and Turing machines. To this purpose Gold offers a mathematical declarative syntax to be as close as possible as pencil-and-paper definitions  

***
## Structures
### Mathematical structures
#### Sets and functions
**Sets** can be defined in different ways according to the intended use and ergonomics
|             | Definition in Gold | Explanation |
| ----------- | ----------- | ----------- |
| Explicit    | `{1, 2, 3, 4}` <br> `{"A", "B", "C"}`     | Defines a set of four `Number` elements <br> Defines a set of three `String` elements|
| Range       |         | |

### Control Structures
#### Loops
**Loop** are expressed as for-loops declaring the loop variable and the range of the loop from the initial index to the final index, as shown in the following snippet

```
 for i := 1 to 10 do
      println("Counter: " + i)
 end
```
This example will print the string message ten times, varying the value of i in the range `1 <= i <= 10`