# Documentation Format

### Explanation

Allows the user to select what format the generated output will be written in.  Currently, the available options are:

- HTML
- DITA
- Word (OpenXML)
- JSON

For more information on the DITA output format, visit http://dita-ot.sourceforge.net/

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