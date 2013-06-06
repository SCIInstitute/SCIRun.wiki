### Global functions
* `addModule("ModuleName")`
  * Adds a new instance of a module to the network. Returns a `PyModule` object.
* `removeModule(ModuleId)`
  * Removes a module by id. Obtain the id from the `PyModule` object you want to remove.
* `modules()`
  * Returns a list of the current modules in the network.
* `executeAll()`
  * Executes the entire network.
* `saveNetwork("filename")`
  * Coming in milestone G.
* `loadNetwork("filename")`
  * Coming in milestone G.
* `quit()`
  * Coming in milestone G.

### Classes
* `PyModule` properties and methods
   * property `id`
      * Returns string id of the module
   * property `stateVars`
      * Returns names of settable fields of module's UI
   * property `input`
      * Returns input `PyPorts` object
   * property `output`
      * Returns output `PyPorts` object
   * method `showUI()`
      * Shows the UI of the module.
   * method `hideUI()`
      * Hides the UI of the module.
   * method `__getattr__`/`__setattr__`
      * This overridden pair of methods allow the user to set arbitrary state variables of the module, i.e., the values in the UI, via their official state names. (FUTURE FEATURE: a hotkey to view the official state names of every part of the UI).

* `PyPorts`
* `PyPort`