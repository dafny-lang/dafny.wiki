Dafny returns messages of three different "error levels" to the Visual Studio Code editor: Errors, warnings, and info messages.
By default, Visual Studio Code underlines all lines for which it got a message.
Often, there are many info messages, and it's confusing to have all lines with info messages underlined.
For instance, there often are many messages like `{:induction x}`, which just means that Dafny successfully proved something by induction on `x`, and this fact is usually not interesting enough to deserve an underlined line, all you want is to be able to look it up in the "Problems" panel.

In order to disable underlining of lines with info messages, go to `C:\Users\%username%\AppData\Roaming\Code\User\settings.json`, or wherever the `settings.json` file of your VS Code is, add the following lines:

```
    "workbench.colorCustomizations": {
        "editorInfo.foreground":    "#00000000"
    },
```
