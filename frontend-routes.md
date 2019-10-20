* `Root`
    * `App`
        * `Nav`
        * (main content)
        * `Sidebar`
        * `Footer`

The following routes defined in `App` will render components between `Nav` and `Sidebar`:
* `/`
    * `Home`
* `/signup`
    * `SessionForm`
* `/login`
    * `SessionForm`
* `/collection/:collectionId`
    * `CollectionShow`

The `Sidebar` is generated from `CollectionIndex`