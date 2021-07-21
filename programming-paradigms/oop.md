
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
   - single
   - multilevel
   - hierarcical
   - multiple
   - hybrid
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

   In JS classes are all runtime, so there is no static polymorphism. But we can have for TS as well with interfaces.
</details>

<details>
   <summary>
      Dependency injection
   </summary><br />

</details>
