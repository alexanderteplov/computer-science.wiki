
<details>
   <summary>
      Pure functions, side effects
   </summary><br />

   ### Idempotence
   Is a property of an expression to have the same output with an equal input. This term is applicable, e.g., to functions or REST API methods.
   Notice, that idempotent function still can have side effects.
   ### Side effects
   Side effects are any effects produced during an execution of some function/method which is not reflected in its output and usually not its direct goal. Examples: modifying a value of a global variable, any other I/O (screen, file, etc.), calling other side-effect functions.
   ### Purity
   Pure functions are idempotent functions without side effects. The purity simplifies a testing process, allows chaining of function calls, allows cashing because of referential transparency.
   ### Referential transparency
   Is a property of an expression to stay the same after replacing it with its corresponding value (and vise-versa). Pure functions are always referentially transparent, and we can easily replace them with their output.
</details>

<details>
   <summary>
      Immutability
   </summary><br />

   Immutability in OOP and FP is a property of an object state being unable to change.

   ### Weak immutability
   The state of an object consists of two parts: its fields (shape/type) and its values (appearance/instance). If an object's shape cannot be changed but its appearance can - we call this weak immutability. In JavaScript, objects are high mutable by design. We can alter their shape as well as their appearance.
   ### Strong immutability
   In contrast, strong immutability means the impossibility of changing anything about an object's state, neither fields nor values. In JavaScript, under the hood, e.g., strings are strongly immutable (but in the language user's point of view, all the primitives in JS are weakly immutable since you do not force them to strong immutability with the const keyword).

   *Links:*
   - [What does immutability really mean in JavaScript?](dottedsquirrel.com/immutability-javascript/)
</details>

<details>
   <summary>
      Functions as first-class entities
   </summary><br />

</details>

<details>
   <summary>
      Functions composition
   </summary><br />

</details>

<details>
   <summary>
      High order functions
   </summary><br />

</details>

<details>
   <summary>
      Recursion
   </summary><br />

</details>

<details>
   <summary>
      Currying/Partial Application/Memoization
   </summary><br />

</details>
