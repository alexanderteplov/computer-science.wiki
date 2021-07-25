
<details>
   <summary>
      Encapsulation
   </summary><br />

   Hiding information inside a paticular namespace (container) to limit direct communication with it. We can have one object/class constists of different variables and functions. Encapsulation prevents or restricts (e.g. read but not write) interaction with some of them.
</details>

<details>
   <summary>
      Abstraction
   </summary><br />

   The process of generalization (also modeling). We change paticular thing by its more general model. Allow us not to be coupled with implementation details, to use any implementation satisfying specific interface.

   Abstract class is a class with at least one abstract method. Abstract class's non abstract methods can have implementations but class itself can't.

   Interface is an asbstract class which methods are only abstract.

</details>

<details>
   <summary>
      Inheritance
   </summary><br />

   An ability of a class/object take some properties from another class/object. In both classical OOP and JS we can inherit a whole method. As for fields: in classical OOP we can only inherit its name and type, in JS we can inherit a field value in addition.

   Types:
   - single (superclass -> subclass)
   - multilevel (superclass -> subclass -> subsubclass)
   - hierarcical (superclass -> (subclass1  subclass2))
   - multiple ((superclass1  superclass2) -> subclass)
   - hybrid (mix of above)
</details>

<details>
   <summary>
      Polymorphism
   </summary><br />

   An ability to have different forms for the same object's property. Applicable to the OOP it's a possibility to call a method with a specific name and get different results depending on the call's details.

   We can determine:
      - static (compile time) polimorphism / overloading:
         one method of one class has several implementations depending on its params
      - dinamic (run time) polimorphism / overriding
         several methods in the relations subclass-superclass can have different implementation with exactly the same name and params, so subclass's method overrides superclass's method

   In JS classes are all runtime, so there is no static polymorphism. But we can have it for TS as well with interfaces.
</details>

<details>
   <summary>
      Dependency injection, IoC
   </summary><br />

   ### Dependency injection

   Direct instantiating object inside a class (e.g. in a constuctor) leads to tigh coupling and hard maintanance and better to be avoided.
   Instead we pass an object as an argument to a class method. The same time we lower coupling using an interface as a parameter type of this method.

   ### IoC

   Abbr IoC stands for inversion of control. This pattern includes dependency injection. A main idea is: code shoudn't decide when and where to instantiate objects. It's better to trust it to a controlling framework, a library or your dedicated module. Either of them is generally called container. So container plays controlling role: khows and care of objects life time, allocates and eliminates them.
</details>
