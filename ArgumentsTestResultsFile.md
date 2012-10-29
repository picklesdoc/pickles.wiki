# Test Results File

### Explanation

Path to the XML results file

### Default Value

None.

### Possible Values

Any path to a valid results file in XML format.

### Usage

* Console

`Pickles.exe --link-results-file=C:\MyProject\Reports\results.xml`

`Pickles.exe -lr=C:\MyProject\Reports\results.xml`

* Powershell

`Pickle-Features -TestResultsFile C:\MyProject\Reports\results.xml`

* MSBuild

<pre>
     &lt;Target Name="document"&gt;
         &lt;Pickles ResultsFile="C:\MyProject\Reports\results.xml" /&gt;
     &lt;/Target&gt;
</pre>

* NAnt

<pre>
     &lt;target name="document"&gt;
         &lt;pickles resultsFile="C:\MyProject\Reports\results.xml" /&gt;
     &lt;/target&gt;
</pre>