# Welcome to the Commentator wiki!

Commentator is a programming language designed to be good at [programming polyglots](https://en.wikipedia.org/wiki/Polyglotism), through the use of commonly used comment symbols in well used languages such as [C](https://en.wikipedia.org/wiki/C_(programming_language)) or [Python](https://www.python.org/).

Commentator has two commands that qualifies it as an official programming language by the consensus on [PPCG](https://codegolf.stackexchange.com/), and may be Turing Complete (it has not yet been proven).

Every symbol not recognized by the interpreter is ignored and doesn't have any affect.

## Memory

Commentator uses two accumulators as a memory system. The accumulators hold a single numerical integer value, such as 100, between -∞ and ∞. Commands operate on the active accumulator, which can be changed through the use of the `<#` command. The active accumulator is referred to as `active` and the inactive as `inactive`

## Commands

| Command Symbol| Description   |
|:-------------:|:-------------:|
| `<space>` | Adds 1 to active |
| `#`  | Converts active to a Unicode character and outputs it |
| `%`  | Modulos active by the inactive |
| `!`  | Multiplies active by inactive |
| `//` | Adds the input to active |
| `--` | Checks if active is a prime number |
| `/*` | Resets active to 0 |
| `*/` | Outputs active as a number |
| `<!` | Floor divides active by inactive |
| `<#` | Swaps active with inactive |
| `e#` | Negates active |
| `{-` | XORs active with 1 |

## For loop

If a line of code begins with a `;` (after a newline), that line is execute the same number of times as the accumulator value. An example could be

<pre>
              
    ;*/#
    */
</pre>

(the first line has 10 spaces)

This will output

    10
    10
    10
    10
    10
    10
    10
    10
    10
    10
    10

## If statement

If a line of code begins with a `:` (after a newline), that line is only executed if the active isn't 0. An example could be

    //--
    :*/

which is a primality checker.