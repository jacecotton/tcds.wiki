## General
Use [region markers](https://marketplace.visualstudio.com/items?itemName=maptz.regionfolder) to allow for folding, especially in really long files:

```js
class Example {
  // #region Example region
  ...
  // #endregion
}
```

## Class organization
List by member type (fields, then properties, then constructor, then methods) and then by access type, descending (public, protected, private).

* Fields will almost always be private.
* Properties (getters/setters) will almost always be public; may be protected.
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