PushGP/Clojush is capable of evolving solutions to a wide variety of problems, and the evolved solutions are often surprising and sometimes kinda cool (but usually not in a way you'd want human programmers to emulate). In this document I'll list some (simplified) evolved programs and walk through their evaluation both as a way of illustrating the kind of things PushGP is capable of, and to provide examples of the evaluation mechanism and at least some of the common instructions in Clojush.

All the programs discussed below are _after_ at least some simplification has been performed. The current simplifier is quite simple and just randomly removes instructions one at a time, and checks to see if that removal changes the behavior on the training cases. If the removal doesn't change the behavior the instruction is "permanently" remove; otherwise it is put back. This is repeated for a given number of steps, and the resulting simplified program is what is discussed here. These simplifications can make a significant difference, sometimes bringing programs with hundreds of instructions down to a dozen or fewer.

# Squirrel Play

This problem is taken from [the CodingBat web site](http://codingbat.com/prob/p135815): 

> The squirrels in Palo Alto spend most of the day playing. In particular,
> they play if the temperature is between 60 and 90 (inclusive). Unless it
> is summer, then the upper limit is 100 instead of 90.
> Given an int temperature and a boolean is_summer, return true if the
> squirrels play and false otherwise.

This uses both the boolean and integer stacks and operators. I also included _just_ `exec_if` from the `code/exec` group; it was clear that we might find a conditional useful but I didn't want all the chaos that comes from pulling in the entire `:exec` group of instructions (especially the combinators like `exec_s`). The first argument here (`in1`) will be the boolean that indicates whether it's summer, and the second argument (`in2`) will be the current temperature.

One simple (and simplified) evolved solution is:

```clojure
(in1 exec_if 100 90 in2 60 integer_lt in2 integer_swap integer_lte boolean_xor)
```

## Checking whether it's summer and `exec_if`

The first four instructions 

```clojure
in1 exec_if 100 90
```

handle the question of whether it's summer and set up the temperature test accordingly. `in1` (whether it's summer) is pushed on the boolean stack. `exec_if` then uses the value on the top of the boolean stack (`in1` in this case) to decide whether to execute the immediately following block of code on the `exec` stack, or the one after. It effectively does this by _removing_ the code block that won't be executed. So in this case, if the top of the boolean stack is `true` (i.e., it is summer), then `exec_if 100 90 …` would leave the `exec` stack looking like `100 …` (where `…` is whatever other instructions were on the exec stack after our `exec_if` example). If, on the other hand, the boolean was `false` (i.e., it is not summer), then `exec_if 100 90 …` would leave the `exec` stack looking like `90 …`. 

Thus executing these first four instructions either pushes 100 on the integer stack if it's summer, or pushes 90 if it's not summer.

## Checking against the lower temperature bound

The next three instructions

```clojure
in2 60 integer_lt
```

essentially ignore the results of the first group (although we'll definitely come back to it) and instead compare the current temperature (`in2`) to the lower bound (60), leaving the boolean value of the expression _in2 < 60_ on top of the boolean stack. Note that this is checking to see if the temperature is _too cold_, so a `true` here will ultimately mean that the squirrels are _not_ playing, and thus that we need to return `false`.

So after executing these initial two groups of instructions:
* The integer stack will contain a single value: 100 if it's summer, and 90 if it's not
* The boolean stack will contain a single value: _in2 < 60_

## Checking against the upper temperature bound

Now we'll return to the upper bound, as the 3 instructions

```clojure
in2 integer_swap integer_lte
```

compare the current temperature (`in2`) with the upper bound currently on the integer stack (either 100 or 90). 
This is a nice example of how Push can push values onto stacks, then temporarily push other values on top of them, returning to the old values at a later point. The first group of instructions pushed either 100 or 90 onto the integer stack, but the second group of instructions ignored that value, working "above" it on the integer stack, and leaving it on top of the integer stack when that group was done. This third group will then "return" to that value and make use of it.

To simplify the discussion below, I'm going to call the value the first group of instructions leaves on top of the 
integer stack (either 100 or 90) `upper_bound` so I don't have to keep saying "100 or 90".

After executing `in2`, the integer stack will have two values: `in2 upper_bound` (where the top of the stack is on the left). The instruction `integer_swap` then swaps the top two items (in this case the only two items) on the integer stack, leaving it as `upper_bound in2`. Then `integer_lte` pops off both of those integers, pushing *in2 ≤ upper_bound* onto the boolean stack. (Operators like `integer_lte` that are order dependent are implemented so they "read correctly" when looking at the program, e.g., `3 5 integer_lte` will be _3 ≤ 5_. This can look "backwards" when looking at the stacks, though; when evaluating `integer_lte` in this example, the integer stack will look like `5 3` if we write it with the top on the left, as we usually do.)

## Computing the final result

Now the boolean stack contains two values (from top to bottom, which I'll call X and Y):
* *in2 ≤ upper_bound* (X)
* *in2 < 60* (Y)

The final instruction, `boolean_xor` takes those two values, X and Y, and pushes their exclusive-or back on the boolean stack to be the final answer. There are several ways to understand this result. One is to note that ![](http://mathurl.com/zeutnh4.png); if the temperature is below 60, it is certainly below both 90 and 100. Then it's [reasonably straightforward to prove](http://www.springer.com/us/book/9780387941158) that ![](http://mathurl.com/zxt6486.png). This tells us that our result is equivalent to ![](http://mathurl.com/ztaa5kb.png), i.e., we will return true if _X_ is true (the temperature is ≤ the upper bound) and _Y_ is false (the temperature is ≥ 60). Thus this is a correct answer and we're done!

Note, however, that despite being correct the use of XOR in the final step wasn't terribly obvious, and probably wouldn't be a common approach for most human programmers. This is fairly common in evolved PushGP programs, where the correctness of programs can often be tricky to ascertain.