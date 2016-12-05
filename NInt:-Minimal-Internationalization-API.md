The NInt API provides and abstraction of the GUIs and NUIs frontend strings and titles.

## API Reference ##

### NIntLocaleName ###

```
global string NIntLocaleName = /* unespecified */;
```

Contains the current locale name in a string. For example: `es` (spanish), `en` (english).

### NIntLocales ###

```
global array<object{code, name}> NIntLocales = /* unespecified */;
```

Contains an array of objects of the form `{code: ..., name: ...}` where `code` is the codename of the language (for example: `en` for english) and `name` is the name of the language (for example: `english`).

### NIntLocaleStrings ###

```
global map<string, recursive_map<string, string>> NIntLocaleStrings = /* unespecified */;
```

Contains a map with the system strings in all supported languages. The map is of the form `NIntLocaleStrings[NIntLocaleName][...]` for the current locale or others (`NIntLocaleStrings[`*language_code*`][`*string*`]`).

The seconds pair can be recursive, for example: the desktop config app messages are in `NIntLocaleStrings[NIntLocaleName]["applications"]["desktopconfig"][`*string*`]`.
