# DFUnit - DataFlex Unit Testing Framework

**DFUnit** is a renewed DataFlex testing framework. It was originally forked from [https://github.com/olaeld/DFUnit](https://github.com/olaeld/DFUnit). Data Access originally forked it to accommodate the framework for multiple reporters like seen in frameworks like doctest. Most importantly support for build-servers was added using a new Console reporter and exit codes. It supports outputting to one of the most used test-data formats **JUnit** which will help for a steady CI flow. The framework is and will stay free.

### Getting Started (DataFlex 26+: add it as a package)

From DataFlex 26 the quickest route is to add DFUnit as a package and copy in the
starter files. Two steps, and nothing in this repository has to be edited:

**1. Add the package.** In the Studio: select the package-manager > Add Package,
or from a command prompt in the workspace folder:

```
df-cli package install <YourWorkspace>.sws https://github.com/NilsSve/Library-DFUnit.git
```

The package lands under the workspace's `DfPkg` folder. Those files are **read-only by
design** - the package manager owns them and replaces them on every update, so nothing
you write should ever live there.

> **The repository was adjusted to not generate any compile warnings**  The folder structure was simplified - everything that used
> to sit under `DFUnit/` is now at the root. A git dependency records **two coupled
> fields**, the commit and the manifest's path *inside the repo at that commit*, so
> `"sws": "DFUnit/DFUnit-26.0.sws"` has to become `"sws": "DFUnit-26.0.sws"` in the same
> edit that moves `"version"` forward. Change one without the other and df-cli reports
> *Failed to configure* and leaves the workspace **BROKEN** - and `package uninstall`
> cannot rescue it, because uninstall configures the workspace first. Removing the
> dependency and adding the package again is the clean route.
>
> **Renamed 2026-09-24, and again 2026-09-25:** the package file is now `RDC-DFUnit-Library.sws` -
> every RDC Tools package is named `RDC-<name>-Library`, with no DataFlex version in the name. The same
> rule applies: the new `"sws"` name goes in the same edit as a `"version"` at or after that commit.

```
SetupUnitTests.bat -AddProject
```

> A dependency added as a **local path** rather than a package gets none of this -
> *"Library ... is a local library and therefore its install files are ignored."* Run the
> `SetupUnitTests.bat` inside the library folder instead.

That drops five files into `AppSrc` and adds `UnitTests.src` to the workspace's project
list (drop `-AddProject` to add the project yourself in the Studio):

| Copied out as | What it is |
|---|---|
| `AppSrc\UnitTests.src` | The test program. **This is the one you add as a project and compile.** You should not need to edit it again. |
| `AppSrc\UnitTests.cfg` | Its project settings: 64-bit, the manifest embedded but never written (build-server compatible), and the program icon. |
| `AppSrc\UnitTests64.exe.manifest` | The program's manifest, a fixed file kept with the source: the new common controls and DPI awareness. Name it `UnitTests.exe.manifest` for a 32-bit program. Most `.gitignore` files leave out `*.exe.manifest` - add an exception for this one (`!**/AppSrc/**/UnitTests*.exe.manifest`). |
| `AppSrc\oUnit_Tests.pkg` | The root fixture - **the only file you edit to add tests**: one `Use` line per test file. |
| `AppSrc\oExample-Tests.pkg` | A worked example showing the fixture shape and the common assertions. Copy it, rename it, delete it when you are done with it. |

> **A project's `.src` must live in the workspace's OWN `AppSrc`** - DataFlex resolves a
> project name against that path only, never against a library's. So nothing inside the
> package can be added as a project, which is why step 2 exists and why the templates
> carry a `.template` suffix. Add one anyway and the Studio reports no error at all: it
> simply does nothing. `df-cli` is more forthcoming -
> *"Project ... could not be found in any AppSrc paths"*.

Compile `UnitTests` and run it. The runner window opens and the example tests pass. From
then on, adding tests is: copy `oExample-Tests.pkg` to `o<Subject>-Tests.pkg`, write the
`{ Published=True }` procedures, add one `Use` line in `oUnit_Tests.pkg`.

For a build server, run it unattended - `Programs\UnitTests64.exe -c -o test_results.xml`
writes JUnit XML and exits 0 when everything passed, -1 when something failed.

### Why the sources live in a `DFUnit` folder

The layout is deliberate, and worth leaving alone.

A library's AppSrc path joins the consuming workspace's include search path. DFUnit's
AppSrc path is the **package root**, and the framework sits one level below it in `DFUnit`,
so every internal include is written `Use DFUnit\Testing\Assert.pkg` and the only bare name
the library contributes to your workspace is `DFUnit.pkg` - the one you actually call.

Put those files directly on the search path instead and they stop being namespaced. Names
like `Globals.pkg`, `Application.pkg`, `Version.pkg` and `Utils.pkg` are ordinary things for
a DataFlex application to have, and the consequence is not a warning - it is a workspace
that will not build, with every error pointing inside DFUnit:

```
While compiling ErrorSystem.pkg:
    (119,1) Error 4328: Undefined symbol in argument GHOERRORTRACKER
While compiling Assert.pkg:
    (13,1) Error 4328: Undefined symbol in argument GHOTESTAPPLICATION
```

That is a real run against a workspace whose only crime was having its own `Globals.pkg`:
it shadowed DFUnit's, so the globals were never defined. A same-basename clash across the
search path resolves by an order the workspace file cannot steer, so it can only be fixed
at the source - which is exactly what the folder prevents.

### Getting Started (DataFlex 19.1 - 25)


The framework code itself is self-sustaining aside from the DataFlex APIs and compiles from DataFlex 19.1 up. Below DataFlex 26 there is no package manager, so add DFUnit the classic way - a library entry pointing at a workspace file for your release - and set the test program up by hand: copy the five files from `Templates` into your workspace's `AppSrc` and drop the `.template` suffix.

**A workspace file ships for each of these versions:** `DFUnit-19.1.sws`, `DFUnit-20.1.sws`, `DFUnit-23.0.sws`, `DFUnit-24.0.sws` and `DFUnit-25.0.sws`, beside `RDC-DFUnit-Library.sws` for the package manager of DataFlex 26. Point your library entry at the one of your version. For a version in between, copy one and change `Version=`; the file is six lines.

No source file starts with a UTF-8 mark: DataFlex 19.1 reads a mark as text and stops there, and the sources are plain ASCII, so the later versions read them the same without it.

Now let's walk through the essentials:

#### Project setup

Should you wish to create a new project that is build-server compatible perform the following actions:

1. Keep the manifest as a fixed file and only embed it - Build Manifest off, Embed Manifest on (the templates
   do): `df-cli` does not write a manifest, so with Build Manifest on a build-server build stops with
   *"manifest file cannot be found"*. With a fixed `UnitTests64.exe.manifest` beside the source both the Studio
   and `df-cli` embed it, and Windows gives the program the new common controls. Without any manifest the
   program gets the old ones, and the buttons of the test-runner window show their text only.
2. Disable suffixes on 64-bit if your build script expects an unsuffixed executable name.

#### Project source

Everything within DFUnit is single-header based, which means that you only ever need to include DFUnit.pkg. From then on it works the same as working with a Windows or Web Application.

1. Create a cApplication instance which will cover ghoApplication and; 
    - Opens the workspace.
    - Parses the command line.
2. Create a cDFUnitTestApplication instance which is our root parent. 
    1. You can Include files within the application to nest the individual fixtures and tests.
    2. You can embed a cTestFixture.
    3. You can embed a cTest.
    4. You can declare published procedures like below.

```DataFlex
Use DFUnit.pkg

Object oApplication is a cApplication
End_Object

Object oTestApplication is a cDFUnitTestApplication
	... Use {file}
    ... Create a fixture
    ... Create a test
    ... Create a published procedure as test
    { Published=True }
    Procedure TrueIsTrue
        Send Assert True "True should be True."
    End_Procedure
End_Object

// Parses the command line, then either shows the test-runner window or runs the
// tests on the console and exits 0 (all passed) / -1 (a test failed).
Send AutoRun of ghoTestApplication
```

3. Call `AutoRun` once, at the bottom of the `.src`. It arbitrates the command line
   (see **Console options** below) and then either opens the test-runner window or
   runs the tests on the console and exits with the appropriate code.

#### Using fixtures

Fixtures have different setup and teardown events. These events are all called before a test is executed. Know that they are recursive; as you start nesting fixtures executing a test will recursively call Setup upward and TearDown the same way afterwards.

In-between there are some events which will give you more flexibility which are also called in the following order.;

- BeforeSetupOneTime
- SetupOneTime
- AfterSetupOneTime
- BeforeSetup
- Setup
- AfterSetup
- BeforeTearDown
- TearDown
- AfterTearDown
- BeforeTearDownOneTime
- TearDownOneTime
- AfterTearDownOneTime

The OneTime events are called before and after each fixture itself but not the individual tests.

#### Using tests

All tests should use the assertion functions which are defined for each type.

```DataFlex
Procedure Assert Boolean bCondition String sAssertMessage
Procedure AssertFalse Boolean bCondition String sAssertMessage
Procedure AssertIAreEqual Integer Expected Integer Actual String sAssertMessage
Procedure AssertNAreEqual Number Expected Number Actual String sAssertMessage
Procedure AssertSAreEqual String Expected String Actual String sAssertMessage
Procedure AssertDTAreEqual DateTime Expected DateTime Actual String sAssertMessage
...
```

#### Skipping a test

A test that is not written yet, or cannot run here, can be skipped (0.1.4 and later). It counts as neither
passed nor failed: the output shows `[Skipped]` and the reason, the summary counts it apart, and the JUnit XML
has a `<skipped>` element. A run with only passed and skipped tests still exits with 0.

```DataFlex
{ Published=True }
Procedure Test_Tax
    Send Skip "Tax: TODO - not filled in yet"
    Procedure_Return
End_Procedure
```

Skip does not end the test, so return right after it. A failed assertion or an unexpected error in the same
test still makes it a failed test.

#### Using tests with Errors

DataFlex works with error numbers and as such we are able to expect them in block-like statements like the following.

```DataFlex
{ Published=True }
Procedure ExpectingAnError
    Send ExpectError DFERR_PROGRAM
        Error DFERR_PROGRAM "An expected error."
    Send UnExpectError DFERR_PROGRAM
End_Procedure
```

Any other error that occurs while a test runs is an **unexpected error**: the test fails, and the error -
its number, text, line and call stack - is in the console output and in the JUnit XML. (Until 0.1.2 such
errors were caught and silently dropped, so a test passed whatever errors it raised; a test suite may show
errors that were always there when it moves to 0.1.2.)

### The test-runner window

`AutoRun` makes the window, `cDFUnitUIPanel`: a main panel with a ClientArea and one view, the icon
`UnitTesting.ico`, and as its title `psProduct` of the application object. The program does not declare
it: DataFlex shows a panel of the program as soon as it is made, so a console run would show it too.
The window brings its own images: they are built into the program, and written to the TEMP folder as
`DFUnit_<name>.ico` when the window opens. Nothing in the project's `.cfg` is needed for them.

- **Run tests!** runs the tests again. **Exit** ends the program.
- **View Top** and **View Bottom** go to the first and the last line of the output.
- **Next Error** (also F3 or Ctrl+N) selects the next line of a failed test; after the last one it starts
  from the top again.

The window opens in the size and at the place it had when it was closed, as long as `pbPreserveEnvironment`
of the application object is True (the default). They are kept in the registry, under `psCompany` and
`psProduct` of the application object. In a console run (`-c`) the window is never shown.

A test that needs a window - to host a control such as an editor - should not page a `Panel` for it in a
console run. A `Panel` shows for a moment when it is paged, even with `Visible_State` False: a blink on the
screen for each test. It also makes itself the program's main panel and the desktop's main window. Make the
host a `ModalPanel` and page it without `Popup`: it shows nothing, and it changes neither.

### Application options

`psTestFixtureName`, Defines the name of the root fixture (The TestApplication).

`pbAutoRun`, **\[Advanced\]** Should you have custom Run() code that invokes the Test Application you can turn this to false.

`pbAutoRunTests`, If using the UI this will immediately start the unit tests instead of waiting for a button click.

`pbUseUIIfInDebugger`, Should `pbUseUI` be false this could override that property if using the debugger.

`pbUseUI`, Indicates whether the UI or Console should run by default.

`pbUseBuiltInUI`, Whether `AutoRun` may open the framework's own test-runner window.
Leave it True unless your program builds a runner window of its own - and even then you
normally need not touch it: `AutoRun` skips the built-in window automatically whenever
the program's main panel is not a `cDFUnitUIPanel`, so a host with its own view keeps full control.

### Console options

`--help (-h)`, prints the DFUnit version and the options.

`--console (-c)`, runs the tests without a window (overrides `pbUseUI` to False). The program exits with
0 when every test passed, and -1 when a test failed or had an unexpected error.

`--gui (-g)`, overrides `pbUseUI` to True.

`--no-autorun (-n)`, overrides `pbAutoRunTests` to False.

`--output (-o) <file>`, also writes the results to the file as **JUnit XML**, the format build servers
read (Jenkins, GitLab, Azure DevOps, the GitHub test-report actions): one `<testsuite>` per fixture, named
by its path, with `tests`, `failures`, `errors` and `time`, and a `<testcase>` with `classname` and `name`
per test. A test with failed assertions counts as one failure, and a test with an unexpected error as one
error.

`--filter (-f) <text>`, runs only the tests whose full name contains `<text>` (case does not matter, and
`_` matches a space, so a procedure name works too). Several texts are separated by `;`, or the option
is given again. A fixture with no selected test is skipped completely, its one-time setup included. A
filter that selects nothing ends the run with -1, so a typo in a build script never gives a green build.

**Test groups** (0.1.5). A fixture can be put in a test group, and every fixture inside it is in that
group too:

```
Object oCustomerTableTests is a cTestFixture
    Set psTestGroup to "database"
    Set pbTestGroupOnRequest to True    // run only when asked for
    ...
```

`--group <names>` runs only the tests of these groups. `--include-group <names>` also runs on-request
groups (`pbTestGroupOnRequest`), which a plain run leaves out - for tests that are slow, or that need
something set up a plain run should not touch, such as a copy of the database. `--exclude-group <names>`
leaves groups out. Several names are separated by `;`, names ignore case, and the group options combine
with `--filter`. A `--group` that selects nothing ends the run with -1, like a filter.

`--list (-l)`, prints the full names of the tests - or of the tests that `--filter` selects - in the order
they run, and exits without running them. A full name is the path of fixtures and the test, for example
`Calendar / Easter / Test Easter Sunday 2026`; it is what `--filter` matches.

```
UnitTests64.exe -c -o test_results.xml                 all tests, JUnit XML for the build server
UnitTests64.exe -c -f "Easter;Whitsun"                 only the tests with Easter or Whitsun in the name
UnitTests64.exe -l -f Easter                           list them first
UnitTests64.exe -c --group database                    only the "database" group
UnitTests64.exe -c --include-group database            all tests, the on-request "database" group too
UnitTests64.exe -c --exclude-group slow                all tests except the "slow" group
```

`--coverage <file>`, writes the names of the methods the test run called to `<file>`, one a line, in
lowercase and as DataFlex names its messages: `msg_<name>` for a procedure, `get_<name>` for a function,
`set_<name>` for a `Procedure Set`. It needs one line in the test program, before `Use DFUnit.pkg`:

```
Define DFUNIT_ENABLE_COVERAGE for 1
Use DFUnit.pkg
```

With it, every method compiled after `DFUnit.pkg` records its own name the first time it runs (DFUnit's
own methods are compiled before, and are not recorded). Without it nothing is recorded, nothing extra is
compiled in, and `--coverage` ends the run with -1. The count starts with the test run: a method that
only runs while the program starts is not counted. Two methods of the same name, in different classes,
share the one name. A tool that knows the source compares the names with the methods there -
[DFUnitTestBuilder](https://github.com/NilsSve/DFUnitTestBuilder) lists the methods no test calls, riskiest
first, and writes test stubs for them.

```
UnitTests64.exe -c --coverage coverage.txt             run the tests and write the methods they called
```
