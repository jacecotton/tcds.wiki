## Class organization
Classes should be organized in the following way:

* Knowing/tracking: What data does this class hold?
  * Fields (private, protected)
* Finding/manipulating: What data can you access and change?
  * Properties (private get/set, protected get/set, public get/set)
* How are instances created?
  * Constructor method
* What does and can this class do?
  * Discovering: Query methods (private, protected, public)
    * Boolean query method names prefix with "to be"-type verbs, like `is`, `has`, `will`, `does`, etc.
    * Data query method names prefix with "acquire"-type verbs, like `get`, `calculate`, `find`, `compute`, etc.
      * If the data query does not use arguments, consider a property `get` method (instead of `this.getFullName()` on the instance of a user object, prefer `this.fullName`).
  * Doing: Command methods (private, protected, public)
    * Modifier command names prefix with "modify"-type verbs, like `set`, `add`, `remove`, etc.
      * If the data modifier does not use arguments any more complex than a single value, consider a property `set` method (instead of `this.setName("Bob")`, prefer `this.name = "Bob"`).
    * Task command names prefix with "perform"-type verbs, like `send`, `connect`, `init`, etc.
    * **Note:** The distinction between modifier/task commands can be subtle and trivial. Don't fret over the semantics, but it can be helpful to think in terms of *idempotence* (yes = modify, no = task), *reversibility* (yes = modify, no = task), and *boundary* (inner = modify, outer = task).

> **Note:** JavaScript does not have a `protected` modifier. Use the double-underscore + class name + snake_case naming convention instead (e.g. `__SomeClass_some_hook`).

Copy-paste boilerplate:
```js
class {
  // #region Private fields
  // #endregion

  // #region Protected fields
  // #endregion

  // #region Public properties
  // #endregion

  // #region Protected properties
  // #endregion

  // #region Private properties
  // #endregion

  // #region Constructor
  // #endregion

  // #region Public query methods
  // #endregion

  // #region Protected query methods
  // #endregion

  // #region Private query methods
  // #endregion

  // #region Public command methods  
  // #endregion

  // #region Protected command methods  
  // #endregion

  // #region Private command methods
  // #endregion
}
```