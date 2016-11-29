Natural uses a desktop-manager independent form of create applications:

## Creating the file ##

Enter to the `natural/bin/` directory and create a new file called `helloworld.js`, then, write in it:

```javascript
/* My awesome helloworld app */

(function()
{
    "use strict";

    // Code Here
}());
```

Now, this is a simple JavaScript template: this only creates a function with a strict parsing of it.

## Adding the code ##

### Metadata ###

When Natural loads an app, it finds a global variable called `NaturalExports`, it's a JSON-like object with the metadata of this app: the template is:

```javascript
// Add this code in the <Code here> section
NaturalExports = {
    "appname": <APPNAME>,
    "appid": <APPID>,
    "pkg": <PACKAGE>,
    "source": {
        "humanReadable": <PROJECT-URL>,
        "machineReadable": <PROJECT-URL>
    },
    "authors": [
        {
            "name": <AUTHOR>,
            "contact": <EMAIL>
        }
    ],
    "autoload": true,
    "categories": [
        <CLASS>
    ],
    "cspValid": true,
    "see": [
        {
            "type": "help",
            "url": <PROJECT-URL>
        }
    ]
};
```

Where:

* `<APPNAME>`: The Name of the application
* `<APPID>`: The ID of the application (see below)
* `<PACKAGE>`: The package of the application (see below)
* `<PROJECT-URL>`: The URL of the project, generally a help page
* `<AUTHOR>`: The author of the app
* `<EMAIL>`: The email of the author (OPTIONAL, you can leave in blank)
* `<CLASS>`: The categories of the app (see below)

#### Application ID ####

The appid is a unique to this app, generally, you can make your app name lowercase, insert some hypens for separation and it works: `MyAwesomeApp` can have an appid of `my-awesome-app` or `myawesomeapp`.

#### PACKAGE ####

Can be one of:

* `essencials`: Core applications, reserved for preinstalled apps.
* `games`: Games.
* `math`: Mathematic.
* `desktop`: Desktop Application (like a file compressor)
* `media`: Audio, Video or other media
* `io`: Input Output app
* `graphs`: Graphics apps, like painting or image editors
* `network`: Network apps
* `office`: Office apps
* `science`: Science apps
* `system`: System apps, like "System tools"
* `utility`: Small utility apps
* `setting`: Settings apps
* `education`: Educational apps
* `development`: Development apps

#### CLASS ####

A list of strings containing words that describes the app. The words can be generated or can be from the [freedesktop additional categories list](https://specifications.freedesktop.org/menu-spec/latest/apas02.html).

### Adding the app ###

After adding the metadata, we can create the app using:

```javascript
NGraphCreateApplication(<APPID>, <APPNAME>, function(args)
{
    // New code here
});
```

Fill again the fields in `<...>`.

### Creating a window ###

In Natural, the recommended system are one-window apps, for create a window use:

```javascript
// Inside CreateApplication
var window = NGraphCreateWindow(<APPID>, <WINTITLE>);
```

`<WINTITLE>` is the window title and again, `<APPID>` is the appid.

Now you can add what you want to the window using `NGraphGetWindowBody(window)`: this function returns a `HTMLElement` where you can add your window data safely. Never apply DOM functions to the `window` directly: it's an opaque type that can be modified without notify between versions of Natural.

## An example app ##

```javascript
(function()
{
    NaturalExports = {
        "appname": "My Awesome Aapp",
        "appid": "my-awesome-app",
        "pkg": "education",
        "source": {
            "humanReadable": "https://github.com/alinarezrangel/node-natural",
            "machineReadable": "https://github.com/alinarezrangel/node-natural"
        },
        "authors": [
            {
                "name": "Alejandro Linarez Rangel",
                "contact": "alinarezrangel@gmail.com"
            }
        ],
        "autoload": true,
        "categories": [
            "awesome",
            "user",
            "gpa"
        ],
        "cspValid": true,
        "see": [
            {
                "type": "help",
                "url": "https://github.com/alinarezrangel/node-natural"
            }
        ]
    };
    NGraphCreateApplication("my-awesome-app", "My Awesome App", function(args)
    {
        var window = NGraphCreateWindow("my-awesome-app", "My Awesome App");
        var mypid = NGraphLoadDataFromWindow(window, "pid");
        var winbody = NGraphGetWindowBody(window);
        var style = NWidgetsCreateAppStyle();
        var snack = NWidgetsCreateSnack(style, "Hello World");
        var button = document.createElement("button");
        button.type = "button";
        button.className = "button color-green";
        button.appendChild(document.createTextNode("Say hello"));
        winbody.appendChild(button);
        winbody.appendChild(snack);
        button.addEventListener("click", function(ev)
        {
            NWidgetsShowSnack(snack);
        });
    });
}());
```
