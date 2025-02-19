Getting started with this project couldn't be easier.  It's two steps, that's all!

# Step 1: Install the NuGet package
Install via NuGet:
```
dotnet add package ColorizedConsole
```

(Further ways of getting the package can be found on the [Installation]() page.)

# Step 2: Use it!
`ColorizedConsole.ConsoleEx` is the main class here.  It wraps `System.Console` and adds additional functionality.

```
ConsoleEx.WriteLine("This is a normal line.");
ConsoleEx.WriteDebugLine("This is a line in the debug color of your choice!.")
```

(See [this page]() for further details on the class itself.)