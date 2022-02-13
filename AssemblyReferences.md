# assembly <assembly> references

Display a tree of the assemblies, types and members that are referenced
by the specified assembly.

## USAGE:

```bash
cilout assembly <assembly> references [OPTIONS]
```

## ARGUMENTS:

* `<assembly>`    Assembly to analyze

## OPTIONS:

* `-h`, `--help`          Prints help information
* `-l, --level <level>`   Metadata level: `assembly`, `types` or `members` (default)
* `--html <file>`         Save output as HTML inside the specified file.
* `--text <file>`         Save output as text inside the specified file

## RETURN CODES:

| Return Code | Description                                                 |
|-------------|-------------------------------------------------------------|
| `0`         | Success                                                     |
| `-1`        | Error while validating the arguments or running the command |
| `-2`        | Error while reading the specified assembly                  |

## EXAMPLES:

```bash
$ cilout assembly bin/Debug/net6.0/cilout.dll references

A: cilout, Version=1.0.0.0, Culture=neutral, PublicKeyToken=null
* AR: Mono.Cecil, Version=0.11.4.0, Culture=neutral, PublicKeyToken=50cebf1cceb9d05e
  * TR: Mono.Cecil.AssemblyDefinition
    * MR: Mono.Cecil.AssemblyDefinition ReadAssembly(System.String)
    * MR: Mono.Collections.Generic.Collection`1<Mono.Cecil.CustomAttribute> get_CustomAttributes()
    * MR: Mono.Collections.Generic.Collection`1<Mono.Cecil.ModuleDefinition> get_Modules()
    * MR: System.Boolean get_HasCustomAttributes()
    * MR: System.String get_FullName()
...
```
