[Rider](https://www.jetbrains.com/rider/) is a nice IDE for editing C# code.  It has a highlighting editor, debugger, and run configurations analogous to IntelliJ.

Although there is no well-maintained Dafny plugin for JetBrains IDEs, it is still possible to get Dafny syntax highlighting on *.dfy files (such as the test files) with the following steps.

1. Clone the `Dafny-VSCode` repository as a sibling directory of the `dafny` repository (or anywhere else you like): https://github.com/DafnyVSCode/Dafny-VSCode
2. Open Preferences in Rider (cmd-,)
3. Go to `Editor` -> `TextMate Bundles`
4. Click the `+` in the bottom left corner
5. Select the `Dafny-VSCode/client/syntaxes` folder
6. Save changes

#### Why isn't Rider code folding my gigantic files like Resolver.cs?

Dafny has large files.  E.g. Translator.cs is close to 20k lines.  Rider only runs analyses and folds code up to some file size less than that.  To allow Rider to work on such files, follow the advice on [this issue](https://rider-support.jetbrains.com/hc/en-us/community/posts/360000137704-No-analysis-has-been-performed-Document-size-has-exceeded-the-threshold-).  Namely, you need to increase the inspections threshold.