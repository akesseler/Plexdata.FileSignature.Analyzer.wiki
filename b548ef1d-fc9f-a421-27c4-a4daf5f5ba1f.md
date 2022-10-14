# SignatureExtension.SplitSignature Method 
 

Splits provided source value into its pieces.

**Namespace:**&nbsp;<a href="97286ba2-415d-f530-aaf2-a4f4bcf9165a">Plexdata.Utilities.Analyzers.Internals.Extensions</a><br />**Assembly:**&nbsp;Plexdata.FileSignature.Analyzer (in Plexdata.FileSignature.Analyzer.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public static string[] SplitSignature(
	this string value
)
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The value to be split into its pieces.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a>[]<br />A list of signature digits. An empty list is returned if provided source is null or empty or whitespace.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">String</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="https://docs.microsoft.com/dotnet/visual-basic/programming-guide/language-features/procedures/extension-methods">Extension Methods (Visual Basic)</a> or <a href="https://docs.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods">Extension Methods (C# Programming Guide)</a>.

## Remarks

This method splits provided source value into its pieces using space, dash, comma or semicolon as splitting characters.
 Be aware, each empty entry is removed as well as each further valid entry is trimmed.

## See Also


#### Reference
<a href="0bd0c4bb-458c-a84a-c868-df60b5661810">SignatureExtension Class</a><br /><a href="97286ba2-415d-f530-aaf2-a4f4bcf9165a">Plexdata.Utilities.Analyzers.Internals.Extensions Namespace</a><br /><a href="29b21ae4-3495-e45a-4ec1-b5aaa26591c2">SignatureExtension.CheckSignature(String[])</a><br /><a href="3707d680-491f-f58e-5001-887f38bfc788">SignatureExtension.MergeSignature(String[], Int32)</a><br />