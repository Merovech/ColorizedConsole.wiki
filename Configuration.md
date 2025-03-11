Configuration is supported in three ways: in code, via JSON file, and via environment variables.  You may call `ConsoleEx.ApplySettings()` to reapply configuration, and that method is also called in the static constructor of `ConsoleEx`.

There is an order of precedence to how settings are applied:

1. If environment variables are set, they are used.
2. If no environment variables are set, the JSON file is used.
3. If no environment variables are set and there is no JSON file, default values are used and are saved as a JSON file.

> [!NOTE]
Mixing and matching JSON and Environment variables is currently not supported.  (It *may* work, but I haven't tested it.) It may be in a future release if there's a need for it.  Set everything in one or the other, and any you don't set will fall back to default values.

### Code
`ConsoleEx` exposes three static variables that can be set in your program.

* `DebugColor`: Used automatically whenever you call `WriteDebug` methods, or may be used in your own code.

* `ErrorColor`: Used automatically whenever you call `WriteError` methods, or may be used in your own code.

* `InfoColor`: Used automatically whenever you call `WriteInfo` methods, or may be used in your own code.

### JSON
`ConsoleEx` looks for a JSON file in the same directory called `cc.config.json` and attempts to parse it to set the three variables mentioned above.  The expected format is as follows:

``` json
{
  "colors": {
    "debugColor": "some_ConsoleColor_ToString()",
    "errorColor": "some_ConsoleColor_ToString()",
    "infoColor": "some_ConsoleColor_ToString()"
  }
}
```
If any errors are encountered -- for example, invalid color values or incorrect property values -- the default values of Yellow, Red, and Green are used.

Any values missing from the JSON (not incorrect, just missing) will revert to the default values.

> [!NOTE]
JSON parsing is all or nothing at the moment -- either it succeeds and every value is set, or it fails and every value gets a default value.

### Environment Variables
`ConsoleEx` also looks for three environment variables (called `"CCDEBUGCOLOR"`, `"CCERRORCOLOR"`, and `"CCINFOCOLOR"`) in the environment variables and attempts to use the color values there.  As with JSON, colors need to match a color in the `ConsoleColors` enum provided by Microsoft.

If any errors are encountered while parsing the values, default values for the respective variable is used.

> [!NOTE]
You don't have to remember the environment variable names if you're setting them in code.  The `Settings` class provides readonly constants you can use.

> [!NOTE]
Environment variables are parsed one at a time, unlike JSON.  Therefore, if one of the three values fails or doesn't exist, it will use the defaults, but the others will work fine.