# Documentation Format

### Explanation

If the user decides to weave test results into the generated output then this specifies what format the test results are in.  This is usually dependent on the test runner that was used to produce the results

**Note**: The value passed to this argument is case-insensitive.  i.e. HTML = html= HtMl

### Default Value

html

### Possible Values

html, json, word, dita

### Usage

* Console

`Pickles.exe --documentation-format=NUnit`

`Pickles.exe -df=NUnit`

* Powershell

`Pickle-Features -DocumentationFormat NUnit`

* MSBuild

    <Target Name="document">
        <Pickles DocumentationFormat="NUnit" />
    </Target>

* NAnt

    <Target Name="document">
        <Pickles documentationFormat="NUnit" />
    </Target>