# IFileSignatureAnalyzer.Analyze Method (Stream, IEnumerable(IFileSignature))
 

Runs file signature analysis on provide *stream*.

**Namespace:**&nbsp;<a href="d70c6395-31c6-4b33-e566-1f3cbfb0ee34">Plexdata.Utilities.Analyzers.Interfaces</a><br />**Assembly:**&nbsp;Plexdata.FileSignature.Analyzer (in Plexdata.FileSignature.Analyzer.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
IEnumerable<IAnalyzerResult> Analyze(
	Stream stream,
	IEnumerable<IFileSignature> signatures
)
```


#### Parameters
&nbsp;<dl><dt>stream</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.io.stream" target="_blank">System.IO.Stream</a><br />The stream (usually a file stream) to be analyzed.</dd><dt>signatures</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="e8a60097-fd24-34fa-d9e2-697fd8b4c48e">IFileSignature</a>)<br />A list of file signatures to be validated.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.collections.generic.ienumerable-1" target="_blank">IEnumerable</a>(<a href="997712d2-27d3-d758-8451-ea464b091822">IAnalyzerResult</a>)<br />A list of matching analyze results. In case of none of the signatures matches the result contains one <a href="2abe84bf-f3fb-c4d3-33eb-196c73798c6f">Unknown</a> entry.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="https://docs.microsoft.com/dotnet/api/system.exception" target="_blank">Exception</a></td><td>Each exception that can come from <a href="f98c1698-90fd-75c1-6771-d104b1315f5d">Validate(Stream)</a> or from <a href="55343148-c95b-2613-c45c-2f1c4722559e">Validate(IEnumerable(IFileSignature))</a>.</td></tr></table>

## Remarks
This method runs the file signature analysis on provide *stream*. This stream must have read as well as seek access.

## See Also


#### Reference
<a href="3cbbd15d-cd32-a964-b0d3-89227f944f27">IFileSignatureAnalyzer Interface</a><br /><a href="7df3c450-19a9-b6c5-afc5-9b3109093262">Analyze Overload</a><br /><a href="d70c6395-31c6-4b33-e566-1f3cbfb0ee34">Plexdata.Utilities.Analyzers.Interfaces Namespace</a><br /><a href="0e000eb7-3635-8de3-df75-517421594e40">IFileSignatureAnalyzer.Analyze(String, IEnumerable(IFileSignature))</a><br /><a href="f98c1698-90fd-75c1-6771-d104b1315f5d">StreamExtension.Validate(Stream)</a><br /><a href="55343148-c95b-2613-c45c-2f1c4722559e">SignatureExtension.Validate(IEnumerable(IFileSignature))</a><br />