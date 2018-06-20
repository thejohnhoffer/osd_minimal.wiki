## In `colors/custom.vim`

- You can highlight the `Viewer` constructor in pale green:
  - `call ColorNode("legend", "Viewer", "palegreen")`

The keyword "legend" indicates that the `Viewer` is a top-level function.

- You can highlight the `drawCanvas` method of `Tile` in red:
  - `call ColorNode("Tile", ".drawCanvas", "red")`

The `.` is needed before any class method like `drawCanvas`.

## In `osd.vim`

- You can remove the `EventSource` and all its methods like this:
  - `call RmNode("EventSource") `
  - `call RmNode("eventsource\..*") `

`RmNode` accepts any regular expression to match node labels.

---

The functions `RmLink`, `addLink`, and `addLink` handle links from function `<A>` to function `<B>`, and they require the explicit parent class of both `<A>` and `<B>`.

- `call RmLink(<parent A>, <parent B>, <A>, <B>)`
  - The `<parent A>` or `<parent B>` can be any class name or the top-level "legend"
  - The `<A>` or `<B>` must begin with a single `.` if a class method
- `call AddLink(<link type>, <parent A>, <parent B>, <A>, <B>)`
  - The `<parent A>`, `<parent B>`, `<A>`, `<B>` behave as in `RmLink`
  - The `<link type>` may be:
    - `""` for a function without return value
    - `"return"` for a function with return value
    - `"callback"` for a callback function call
    - `"event"` for an event handler call
- `call AddLinks(<link type>, <parent A>, <parent B>, <pairs>)`
  - The `<parent A>`, `<parent B>` behave as in `RmLink` or `AddLink`
  - The `<pairs>` is an array of arrays of the following format:
    - Either `[<A>, <B>, <optional link type>]`
       - The `<optional link type>` overwrites the `<link type>`
    - Or `[<A>, <B>]`