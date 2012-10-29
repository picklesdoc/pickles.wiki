# Output Directory

### Explanation

The folder where Pickles will put the generated output

### Default Value

None as yet. (should be the value of the TEMP environment variable, will fix in later version)

### Possible Values

Any valid directory path, either absolute or relative.

### Usage

* Console

`Pickles.exe --output-directory=C:\GeneratedDocs`

`Pickles.exe -o=C:\GeneratedDocs`

* Powershell

`Pickle-Features -OutputDirectory C:\GeneratedDocs`

* MSBuild
```xml
    <Target Name="document">
        <Pickles OutputDirectory="C:\GeneratedDocs" />
    </Target>
```
* NAnt
```xml
    <target Name="document">
        <pickles output="C:\GeneratedDocs" />
    </target>
```