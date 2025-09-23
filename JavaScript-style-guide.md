## Class organization
List by member type (fields, then properties, then constructor, then methods) and then by access type, descending (public, protected, private).

* Fields will almost always be private.
* Properties (getters/setters) will almost always be public.
* JavaScript does not have a `protected` keyword; prefix with double-underscore instead (`__SomeClass_some_method`).
* Methods can generally be organized by whether they're query or command methods.
  * Query methods are pure and simply return values.
  * Command methods typically modify state and/or perform tasks.

Copy-paste boilerplate:
```js
class {
  // #region Private fields
  // #endregion

  // #region Public properties
  // #endregion

  // #region Constructor
  // #endregion

  // #region Public methods
  // #endregion

  // #region Protected methods
  // #endregion

  // #region Private methods
  // #endregion
}
```