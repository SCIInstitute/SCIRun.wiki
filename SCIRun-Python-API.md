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
* `PyModule` 
  * Properties

    * `id`
      * Returns string id of the module
    * `stateVars`
      * Returns names of settable fields of module's UI
    * `input`
      * Returns input `PyPorts` object

* `PyPorts`
* `PyPort`