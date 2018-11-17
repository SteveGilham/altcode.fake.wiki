The package contains the module `AltCode.Fake.DotNet.Gendarme` which requires qualified access.

## Example

```
Target.create "Gendarme" (fun _ ->
  Directory.ensure "./_Reports"
  [ ("./Build/rules-fake.xml",
     [ "_Binaries/AltCode.Fake.DotNet.Gendarme/Debug+AnyCPU/AltCode.Fake.DotNet.Gendarme.dll" ]) ]
  |> Seq.iter (fun (ruleset, files) ->
       Gendarme.run { Gendarme.Params.Create() with WorkingDirectory = "."
                                                    Severity = Gendarme.Severity.All
                                                    Confidence = Gendarme.Confidence.All
                                                    Configuration = ruleset
                                                    Console = true
                                                    Log = "./_Reports/gendarme.html"
                                                    LogKind = Gendarme.LogKind.Html
                                                    Targets = files }))
```

## API details

To perform a Gendarme analysis use 
```
Gendarme.run (parameters:Gendarme.Params) : unit
```
The input type is 
```
type Gendarme.Params =
  { /// Path to gendarme.exe
    ToolPath : string
    /// Working Directory
    WorkingDirectory : string
    /// Specify the rule sets and rule settings. Default is 'rules.xml'.
    Configuration : string
    /// Specify a rule set from configfile. Default is 'default'.
    RuleSet : string
    /// Save the report to the specified file.
    Log : string
    /// Report type.
    LogKind : LogKind
    /// Do not report defects listed in the specified file.
    Ignore : string seq
    /// When present and > 0 , stop reporting after this many defects are found.
    Limit : uint8
    /// True -> Show defects on the console even if Log is specified
    Console : bool
    /// True -> Used to disable progress and other information which is normally written to stdout.
    Quiet : bool
    /// When present and > 0 additional progress information is written to stdout
    Verbosity : uint8
    /// Specify the assemblies to verify.
    Targets : string seq
    /// Filter defects for the specified severity levels.
    /// Default is 'medium+'
    Severity : Severity
    /// Filter defects for the specified confidence levels.
    /// Default is 'normal+'
    Confidence : Confidence
    /// Fail the build if a defect is reported
    /// Default is true
    FailBuildOnDefect : true }
 static member Create()
```
The default value emitted by `Create()` is equivalent to the command line 
```
gendarme.exe --console --severity medium+ --confidence normal+
```
where the default tool-path for `gendarme.exe` is the result of a search within and below the current working directory (**NOT** the value in the `WorkingDirectory` field).

The enumeration types used are
```
/// Nudge severity or confidence levels
type Gendarme.Grade =
  | Plus
  | Neutral
  | Minus

/// Filter defects for the specified severity levels.
/// Default is 'medium+' (i.e. `Gendarme.Severity.Medium Gendarme.Plus`)
type Gendarme.Severity =
  | All
  | Audit of Grade
  | Low of Grade
  | Medium of Grade
  | High of Grade
  | Critical of Grade

/// Filter defects for the specified confidence levels.
/// Default is 'normal+'  (i.e. `Gendarme.Confidence.Normal Gendarme.Plus`)
type Gendarme.Confidence =
  | All
  | Low of Grade
  | Normal of Grade
  | High of Grade
  | Total of Grade

/// Option type to configure Gendarme's target output.
type Gendarme.LogKind =
  | Text
  | Xml
  | Html
```
