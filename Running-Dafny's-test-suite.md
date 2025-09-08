Update: This page describes testing with the `lit` tool. The project is moving to testing with an xUnit system, which is described 
[here](https://github.com/dafny-lang/dafny/tree/master/Source/IntegrationTests/TestFiles/LitTests/LitTest/README.md). The lit-based testing mechanism may be disabled in the future.

------------------------

We use the [LLVM integrated tester (lit)](https://llvm.org/docs/CommandGuide/lit.html) to test Dafny.

Dafny's test suite is located in the `Test` directory.

We provide a global lit configuration in the main test directory: `Test/lit.site.cfg`. We additionally provide local test configurations within some of the `Test/*` directories, such as for example `Test/comp/lit.local.cfg`.

lit is additionally instrumented in the headers of the test files. Each `*.dfy` file within the test suite provides information on how to call Dafny on itself, which is then combined with the global and local configurations. The test's output is then compared to the corresponding `*.dfy.expect` file via `diff`.

lit stores temporary outputs in an `Output` directory adjacent to the particular test file in the directory structure. If you encounter unexpected issues, you can get additional output by running lit in verbose mode (`lit --verbose`).

lit, by default, runs tests in parallel. For performance measurements, run lit with the `-j 1` option.

### Cygwin

**Known Issue:** When running lit on Cygwin, with Cygwin's Python installation, Dafny/Boogie seem to be confused about the correct path separator: they try to interpret files passed to it with absolute path (starting with `/`) as command line flags. A workaround is to run lit from a Windows shell using Windows' Python installation: e.g. it works for me running lit from the Anaconda prompt after installing lit there: `conda install -c conda-forge lit`. Please let us know if you know a better solution.

# Running DafnyLanguageServer and DafnyPipeline tests

The tests are in the projects `DafnyLanguageServer.Test` and `DafnyPipeline.Test`. You can either run them through most IDEs or on the command line:

* **IDE**: For example, in Visual Studio you can open the *Test Explorer* view:
This view allows you to run (and debug) the whole test suite using the *Play* button or individual tests by right-clicking them.

![image](https://user-images.githubusercontent.com/18049310/144995954-d07e15b6-30f0-440a-a816-066c2942df1c.png)

* **Command line**: You can also execute the tests through the command line:
```sh
dotnet test .\Source\DafnyLanguageServer.Test\DafnyLanguageServer.Test.csproj
```

It's important to note that you may have to place *z3* in the build directory of the tests. That's `DafnyLanguageServer.Test/bin/Debug/net6.0` and `DafnyLanguageServer.Test/bin/Release/net6.0`, depending on your build settings. Alternatively, you can ensure that `z3/bin`'s directory is accessible from the `PATH` environment variable.

# Measuring code coverage of the Dafny implementation

We are working towards being able to effectively measure the code coverage of the regression test suite: switching to the xUnit-based LIT test runner was a helpful first step, but we still need to be able to execute multiple test cases with the same .NET process, and/or merge coverage results in CI.

It is fairly straightforward to measure what code is hit when handling a particular set of Dafny files, however. The steps here are the most flexible since they can be used on arbitrary inputs and not just regression test cases, but it's likely possible to get an easier and smoother workflow working within an IDE for test cases - edits welcome!

1. (one time only) Install the `coverlet` and `reportgenerator` .NET tools.

```
dotnet tool install --global coverlet.console
dotnet tool install --global dotnet-reportgenerator-globaltool
```

2. `cd` to the directory containing the Dafny DLLs (either an unzipped release or the `Binaries` directory of a git clone).

3. Invoke the Dafny CLI using the coverlet tool, which will store the raw coverage data to the given file path.

```
coverlet . --target "dotnet" --targetargs "Dafny.dll <dafny CLI arguments>" -f cobertura -o /path/to/output/coverage.cobertura.xml
```

4. Run the `reportgenerator` tool to create a HTML report from the raw data.

```
reportgenerator -reports:/path/to/output/coverage.cobertura.xml -targetdir:/path/to/report/directory -reporttypes:HTML
```

5. Navigate to `/path/to/report/directory/index.html` in a browser and enjoy!