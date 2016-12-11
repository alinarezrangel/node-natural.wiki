The NGraph (Natural Minimal Graphical API) provides you a desktop-independent way for write applications for Natural, they have a set of functions with only prototypes: the implementation is unknown but it have some requirements.

## API Reference (current version: 0.2) ##

### NGraphCreateWindow ###

```
@[NoThrows, AlwaysReturn, StrongReturnType]
NaturalWindow|null NGraphCreateWindow(string name, string title);
```

This function creates a new window and returns it. The window can be a JSON object, a JavaScript object, a HTML DOM function return value or **any** opaque type while all others API calls can receive it as input for the `NaturalWindow` type.

This function **never**:

* Returns `undefined`
* Throws an error
* Returns a non-window object in a successful case

The usage of this function is:

```javascript
var window = NGraphCreateWindow(APPID, "my example title");
if(window == null)
{
    // Error!
}
else
{
    // Done!
}
```

Where `APPID` is your applications ID (the same than the `NGraphCreateApplication` call and the same than the manifest).

### NGraphGetWindowBody ###

```
@[NoThrows, AlwaysReturn, StrongReturnType]
HTMLElement NGraphGetWindowBody(NaturalWindow window);
```

This functions returns a valid `HTMLElement` where you can add your window's content. This returned object have the standard DOM methods defined by the browser. The function can return a `HTMLElement`-child object: like a `HTMLDivElement` or `HTMLSectionElement`.

This function **never**:

* Returns `null` or `undefined`
* Throws an error
* Returns a non-DOM valid object

The usage is:

```javascript
var window = NGraphCreateWindow(...);
...

var body = NGraphGetWindowBody(window);
body.appendChild(document.createTextNode("Hello"));
```

You should not modify in any form the returned value itself, if you requires, for example, center a text use instead a wrapping `div` around your window: this is safe because the returning value have at least these properties:

```css
/* Minimal CSS3 for ANY window body */

position: relative;
display: block;
padding: 0px;
margin: 0px;
border: 0px;
background-color: white; /* Can be different: see Atom.BkgColor */
color: black; /* Can be different: see Atom.Color */
border-radius: 0px; /* Can be different: see Atom.Geometry */
user-select: text; /* Can be different: see Atom.Selection */
```

### NGraphWindowAddEventListener ###

```
@[NoThrows]
any NGraphWindowAddEventListener(NaturalWindow window, string event_name, callable handler);
```

This functions adds an event listener **to the window**, the `event_name` can be:

* Any of the HTML events.
* `iconify`: When the window is minimized.
* `deiconify`: When the window is unminimized.
* `maximized`: When the window is maximized.
* `unmaximized`: When the window is unmaximized.
* `exit`: When the window is closed.
* `opened`: When the window is opened (never triggered using NGraph, only when contacting directly the desktop manager).
* `resized`: When the window is resized.

These events **does not have any special order**.

This function **never**:

* Throws an error

For example:

```javascript
var window ...
...

NGraphWindowAddEventListener(window, "iconify", function(event)
{
    NGraphDesktopNotify(/* from: */ window, /* message: */ "You minimized me!");
});
```

### NGraphCreateApplication ###

```
@[NoThrows]
any NGraphCreateApplication(string appid, string title, callable handler);
```

This functions registers a new application to the system, the APPID value (used for creating windows and others) should be `appid` and the title (the user-visible name) is `title`. The `handler` callable will be called when the system needs to open the application.

The handler can receive one optional argument: an `Array` created with the JavaScript's natives `[...]` with the arguments. The handler can ignore this argument or use it, for example: a file manager can receive one optional argument: the path where it should be started.

This function **never**:

* Throws an error

For example:

```javascript
NGraphCreateApplication("myawesomeapp", "My Awesome App", function(args)
{
    var window = NGraphCreateWindow("myawesomeapp", "My Awesome App");
    ...
});
```

### NGraphDestroyWindow ###

```
@[NoThrows]
any NGraphDestroyWindow(NaturalWindow window);
```

This function destroys **the window and all it's data**. Any access of use of the window after this should be ill-formed and invalid, with unspecified behavior.

### NGraphWindowSetAtom ###

**Note**: This technology is experimental and may not work correctly.

```
@[NoThrows]
any NGraphWindowSetAtom(NaturalWindow window, string atom_name, string|stringable atom_value);
```

Sets the atom `atom_name` to the result of calling `toString` in `atom_value`.

Each desktop manager can create and use his own atoms, but the reserved atoms are:

* `instantRemove` (`Atom.InstantRemove`): If set to `"true"` (default) when the `exit` event is triggered, the DE will call `NGraphDestroyWindow` on the window, otherwise, it will not do nothing.
* `showTitlebar` (`Atom.ShowTitlebar`): If set to `"true"` (default) the titlebar is showed in the window, otherwise, the titlebar will be hidden.
* `titlebarColor` (`Atom.TitlebarColor`): If set to anything else than `""`, it should be a Generation color class that will be applied to the titlebar.
* `bkgcolor` (`Atom.BkgColor`): If set to anything else than `""`, it should be a Generation color class that woll be applied to the window body.
* `fgcolor` (`Atom.Color`): Like `Atom.BkgColor`, but applied to the text instead of the background.
* `bdyselecting` (`Atom.Selection`): If set to `"true"` (default), the user can select text from the window body, otherwise, it can not.
* `bdygeometry` (`Atom.Geometry`): If set to anything else than `""`, it should be a valid CSS3 value for the `border-radius` property.

Any of these atoms are required and it may not be implemented in the desktop environments.

### NGraphWindowGetAtom ###

**Note**: This technology is experimental and may not work correctly.

```
@[NoThrows]
string|null NGraphWindowGetAtom(NaturalWindow window, string atom_name);
```

Gets an atom setted by `NGraphWindowSetAtom`.

### NGraphWindowSetFocus ###

```
@[NoThrows]
any NGraphWindowSetFocus(NaturalWindow window);
```

Push to window to the front and set it with focus.

### NGraphDesktopNotify ###

```
@[NoThrows]
any NGraphDesktopNotify(string title, string message, int priority);
```

Push a new desktop notify (generally, an toastbar modified).

**Note**: The desktop notify is only for **very important** notifications, for simple notifications, use the toastbar (with timeout) or snackbar (waits for be closed).

Priority table:

Priority           | Value
------------------ | ----------------
Low (notification) | 0
Normal             | 1
High               | 2
Warning            | 3
Fatal error        | 4
Reserved           | 5

### NGraphRequestPID ###

```
@[NoThrows, AlwaysReturn, StrongReturnType, NoApp]
NaturalPID NGraphRequestPID(string appid, string appname);
```

This functions requests a UI-independent ProcessID for the client.

### NGraphStoreDataInWindow ###

```
@[NoThrows]
any NGraphStoreDataInWindow(NaturalWindow window, string key, string value);
```

Stores a string data in this window. Because some keys may be reserved, all your stored keys should start with `"application"`. The standard reserved keys are:

* `"pid" [read-only]`: The window process ID.
* `"title" [read-only]`: The window title.
* `"defaultTop" [read-only]`: The window top (y) coordinate.
* `"defaultLeft" [read-only]`: The window left (x) coordinate.
* All window atoms.

### NGraphLoadDataFromWindow ###

```
@[NoThrows, AlwaysReturn, StrongReturnType]
string NGraphLoadDataFromWindow(NaturalWindow window, string key);
```

Gets a data setted by `NGraphStoreDataInWindow`, or a standard key value.

### NGraphOpenApplication ###

```
@[NoThrows, AlwaysReturn]
any NGraphOpenApplication(string appid, array<any> args);
```

Opens an application created using `NGraphCreateApplication` searchng by it's appid. The application is opened with the arguments `args` and the returned app value is returned here.
