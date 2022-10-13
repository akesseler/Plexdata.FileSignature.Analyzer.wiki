<p align="center">
  <a href="https://github.com/akesseler/Plexdata.FileSignature.Analyzer/blob/master/LICENSE.md" alt="license">
    <img src="https://img.shields.io/github/license/akesseler/Plexdata.FileSignature.Analyzer.svg" />
  </a>
  <a href="https://github.com/akesseler/Plexdata.FileSignature.Analyzer/releases/latest" alt="latest">
    <img src="https://img.shields.io/github/release/akesseler/Plexdata.FileSignature.Analyzer.svg" />
  </a>
  <a href="https://github.com/akesseler/Plexdata.FileSignature.Analyzer/archive/master.zip" alt="master">
    <img src="https://img.shields.io/github/languages/code-size/akesseler/Plexdata.FileSignature.Analyzer.svg" />
  </a>
  <a href="https://github.com/akesseler/Plexdata.FileSignature.Analyzer/wiki" alt="wiki">
    <img src="https://img.shields.io/badge/wiki-API-orange.svg" />
  </a>
</p>







D0 CF 11 E0 A1 B1 1A E1 mit ins default rein ist word doc und xls etc...



The idea is to have a tool that checks the file content for a particular byte sequence to verify that an extension fits the file type.

Sortierung nach Signsture ist erforderlich und zwar die längste zuerst... Bsp.:

00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 01 42 44
00 01 44 54
00 

Auf BOM eventuell rücksicht nehmen: (auf wikipedia gab es keine anderen Signaturen, bei denen so was am "Anfang" stand)
EF BB BF:		utf-8
FF FE:			utf-16 le
FE FF:			utf-16 be
FF FE 00 00:	utf-32 le
00 00 FE FF:	utf-32 be



Configuration 

FileType {
	Name: String/optional
	Description: String/optional
	Signatures [
		Signature: String as byte representation XX XX ?? ?? ?? XX => XX = Hex value, ?? Placeholder (ignore chars)
		Endianness: (little-endian), (big-endian), Unknown/Unspecified
	]
	Extensions [
		String list of possibly assigned file extensions
	]
}

see: https://en.wikipedia.org/wiki/List_of_file_signatures









## Plexdata File Signature Analyzer

The _Plexdata File Signature Analyzer_ is a utility to analyze binary signatures of any file type.

## Table of Contents

1. [Licensing](#licensing)
1. [Framework](#framework)
1. [Features] (#features)
1. [Examples](#examples)
1. [Signatures](#signatures)
1. [Downloads](#downloads)
1. [Documentation](#documentation)
1. [Known Issues](#issues)
1. [Visions](#visions)


### Licensing <a name="licensing"></a>

The software has been published under the terms of _MIT License_.

### Framework <a name="framework"></a>

Current target framework of this library is the _.NET Standard v2.0_.

### Features <a name="features"></a>

Main feature of this library is that users are able to define their own signature setups. But this 
library provides a set of [default signatures](#signatures) setup as well.

Another feature is the possibility to use signature placeholders. This might be very useful in cases 
when only a portion of a byte sequence describes a file signature. An example of such use case is for 
instance a version number within a file signature. Such a version number might be independent of a 
particular file signature and can vary from file to file.

Furthermore, files with _Byte Order Mark_ (BOM) are also supported. This means each of following BOM 
sequences are skipped automatically.

|Bytes|Name|
|---|---|
|EF BB BF|UTF-8|
|FF FE|UTF-16 LE|
|FE FF|UTF-16 BE|
|FF FE 00 00|UTF-32 LE|
|00 00 FE FF|UTF-32 BE|

Unfortunately, only one signature setup with just one single offset is supported per file type. But 
this might change in future versions.

### Examples <a name="examples"></a>

#### Simple Usage

The example below shows how to use the functionality of the _Plexdata File Signature Analyzer_ library. Keep in mind, this 
example assumes a user defined data model named `ProgramSettings` with one property named `Title`.

```
var options = SettingsFactory.Create<ISettingsOptions>(
    SettingsPattern.JsonPattern, StorageLocation.ExecutableFolder, "program.settings");

Console.WriteLine(options.GetFullPath());

var reader = SettingsFactory.Create<ISettingsReader<ProgramSettings>>();

if (!reader.TryRead(options, out ProgramSettings settings))
{
    settings = new ProgramSettings() { Title = "My Title" };
}

Console.WriteLine(settings.Title);

var writer = SettingsFactory.Create<ISettingsWriter<ProgramSettings>>();

writer.TryWrite(options, settings);
```

As shown in example above, _Plexdata File Signature Analyzer_ firstly tries to read a settings file of type JSON, with an 
extension of `program.settings` and within the executable´s directory.

If this was not possible (because of that file does not yet exist) an instance of the user defined data model is created 
manually.

After that it is tried to save that data model into the settings file referenced by created `options`.

If the code above is executed twice, the previously created settings file will be loaded from the executable´s directory.

#### Dependency Injection

In this section it is wanted to show how _Plexdata File Signature Analyzer_ can be used together with _Dependency Injection_.
The example below uses Unity as dependency container as well as as a typical container registration extension method. The 
scenario discussed in this example shows the registration of a settings file that only includes special project settings.
Furthermore, the model `ProjectSettings` is assumed. This model is indeed not a part of the _Plexdata File Signature Analyzer_ 
library.

```
public static IUnityContainer PerformRegistration(this IUnityContainer container)
{
    if (container == null)
    {
        return container;
    }

    container.RegisterFactory<ISettingsOptions>("ProjectSettingsOptions",
        x => SettingsFactory.Create<ISettingsOptions>(
            SettingsPattern.JsonPattern, StorageLocation.ExecutableFolder, "project.data"
        ));

    container.RegisterFactory<ISettingsReader<ProjectSettings>>("ProjectSettingsReader",
        x => SettingsFactory.Create<ISettingsReader<ProjectSettings>>());

    container.RegisterFactory<ISettingsWriter<ProjectSettings>>("ProjectSettingsWriter",
        x => SettingsFactory.Create<ISettingsWriter<ProjectSettings>>());

    return container;
}
```

As show above first of all the factory for `ISettingsOptions` is registered with a specific name called `"ProjectSettingsOptions"` 
is registered. The factory method `SettingsFactory.Create()` contains a list of parameters that are used to initialize each 
instance of `ISettingsOptions`. With a closer look at these parameters the underlying settings file is of type JSON, and is 
located inside the directory of the executing assembly, and uses the extension `"project.data"`.

As next the factories for `ISettingsReader` and `ISettingsWriter` are registered. Both registrations using a custom defined 
data model maned `ProjectSettings`. Additionally, these factories are registered under the names `"ProjectSettingsReader"` 
and `"ProjectSettingsWriter"`. Finally, both registrations do not take any additional parameter.

With the above dependency container registration in mind, it becomes possible to inject these interface into other classes.

Here an example of constructor injection.

```
public MyProjectSettingsManager(
    [Dependency("ProjectSettingsOptions")] ISettingsOptions options,
    [Dependency("ProjectSettingsReader")] ISettingsReader<ProjectSettings> reader,
    [Dependency("ProjectSettingsWriter")] ISettingsWriter<ProjectSettings> writer)
{
    this.options = options ?? throw new ArgumentNullException(nameof(options));
    this.reader = reader ?? throw new ArgumentNullException(nameof(reader));
    this.writer = writer ?? throw new ArgumentNullException(nameof(writer));
}
```

As next an example of property injection, that works pretty much alike.

```
[Dependency("ProjectSettingsOptions")]
public ISettingsOptions Options { get; set; }

[Dependency("ProjectSettingsReader")] 
public ISettingsReader<ProjectSettings> Reader { get; set; }

[Dependency("ProjectSettingsWriter")] 
public ISettingsWriter<ProjectSettings> Writer { get; set; }
```

### Signatures <a name="signatures"></a>

In this section please find the list of all default file signatures supported by this library at 
the moment.

|Signature|Offset|Name|Extensions|Remarks|
|---|---|---|---|---|
|4D 5A|0|Executable|.exe .scr .sys .dll .fon .cpl .iec .ime .rs .tsp .mz|DOS MZ executable and its descendants (including NE and PE)|
|89 50 4E 47 0D 0A 1A 0A|0|PNG Image|.png|Image encoded in the Portable Network Graphics format|
|37 7A BC AF 27 1C|0|7 Zip|.7z|7 Zip file format|
|3C 3F 78 6D 6C 20|0|XML (UTF-8)|.xml|XML file format (UTF-8)|
|3C 00 3F 00 78 00 6D 00 6C 00 20 00|0|XML (UTF-16 LE)|.xml|XML file format (UTF-16 LE)|
|00 3C 00 3F 00 78 00 6D 00 6C 00 20|0|XML (UTF-16 BE)|.xml|XML file format (UTF-16 BE)|
|50 4B 03 04|0|PK ZIP|.zip .aar .apk .docx .epub .ipa .jar .kmz .maff .msix .odp .ods .odt .pk3 .pk4 .pptx .usdz .vsdx .xlsx .xpi|Zip file format and formats based on it, such as EPUB, JAR, ODF, OOXML|
|50 4B 05 06|0|PK ZIP (empty archive)|.zip .aar .apk .docx .epub .ipa .jar .kmz .maff .msix .odp .ods .odt .pk3 .pk4 .pptx .usdz .vsdx .xlsx .xpi|Zip file format and formats based on it, such as EPUB, JAR, ODF, OOXML|
|50 4B 07 08|0|PK ZIP  (spanned archive)|.zip .aar .apk .docx .epub .ipa .jar .kmz .maff .msix .odp .ods .odt .pk3 .pk4 .pptx .usdz .vsdx .xlsx .xpi|Zip file format and formats based on it, such as EPUB, JAR, ODF, OOXML|
|53 51 4C 69 74 65 20 66 6F 72 6D 61 74 20 33 00|0|SQLite Database|.sqlitedb .sqlite .db|SQLite database file|
|00 00 01 00|0|Icon File|.ico|Computer icon encoded in ICO file format|
|1F 9D|0|TAR ZIP|.z .tar.z|Compressed file (often tar zip) using Lempel-Ziv-Welch algorithm|
|1F A0|0|TAR ZIP|.z .tar.z|Compressed file (often tar zip) using LZH algorithm|
|42 5A 68|0|BZIP2|.bz2|Compressed file using Bzip2 algorithm|
|75 73 74 61 72 00 30 30|257|TAR ZIP (POSIX)|.tar|Compressed file tar archive|
|75 73 74 61 72 20 20 00|257|TAR ZIP (GNU)|.tar|Compressed file tar archive|
|D0 CF 11 E0 A1 B1 1A E1|0|Microsoft Office File|.doc .xls .ppt .msi .msg|Compound File Binary Format, a container format defined by Microsoft COM. It can contain the equivalent of files and directories. It is used by Windows Installer and for documents in older versions of Microsoft Office. It can be used by other programs as well that rely on the COM and OLE API's.|
|7B 5C 72 74 66 31|0|Rich Text|.rtf|Rich text file format|
|4D 53 43 46|0|Microsoft Cabinet|.cab|Microsoft cabinet file|
|47 49 46 38 37 61|0|GIF Image (GIF87a)|.gif|Image file encoded in the Graphics Interchange Format (GIF)|
|47 49 46 38 39 61|0|GIF Image (GIF89a)|.gif|Image file encoded in the Graphics Interchange Format (GIF)|
|49 49 2A 00|0|TIFF Image (little-endian)|.tif .tiff|Tagged Image File Format (TIFF)|
|4D 4D 00 2A|0|TIFF Image (big-endian)|.tif .tiff|Tagged Image File Format (TIFF)|
|FF D8 FF DB|0|JPEG Image|.jpg .jpeg|JPEG raw or in the JFIF or Exif file format|
|FF D8 FF E0 00 10 4A 46 49 46 00 01|0|JPEG Image|.jpg .jpeg|JPEG raw or in the JFIF or Exif file format|
|FF D8 FF EE|0|JPEG Image|.jpg .jpeg|JPEG raw or in the JFIF or Exif file format|
|FF D8 FF E1 ?? ?? 45 78 69 66 00 00|0|JPEG Image|.jpg .jpeg|JPEG raw or in the JFIF or Exif file format|
|FF D8 FF E0|0|JPEG Image|.jpg|JPEG raw or in the JFIF or Exif file format|
|00 00 00 0C 6A 50 20 20 0D 0A 87 0A|0|JPEG Image|.jp2 .j2k .jpf .jpm .jpg2 .j2c .jpc .jpx .mj2|JPEG 2000 format|
|FF 4F FF 51|0|JPEG Image|.jp2 .j2k .jpf .jpm .jpg2 .j2c .jpc .jpx .mj2|JPEG 2000 format|
|52 61 72 21 1A 07 00|0|RAR ZIP (v1.50)|.rar|Roshal ARchive compressed archive v1.50 onwards|
|52 61 72 21 1A 07 01 00|0|RAR ZIP (v5.00)|.rar|Roshal ARchive compressed archive v5.00 onwards|
|25 21 50 53|0|PS Document|.ps|PostScript document|
|25 21 50 53 2D 41 64 6F 62 65 2D 33 2E 30 20 45 50 53 46 2D 33 2E 30|0|EPS Document (v3.0)|.eps .epsf|Encapsulated PostScript file version 3.0|
|25 21 50 53 2D 41 64 6F 62 65 2D 33 2E 31 20 45 50 53 46 2D 33 2E 30|0|EPS Document (v3.1)|.eps .epsf|Encapsulated PostScript file version 3.1|
|49 54 53 46 03 00 00 00 60 00 00 00|0|CHM Help|.chm|MS Windows HtmlHelp Data|
|25 50 44 46 2D|0|PDF Document|.pdf|PDF document|
|52 49 46 46 ?? ?? ?? ?? 57 41 56 45|0|WAV File|.wav|Waveform Audio File Format|
|52 49 46 46 ?? ?? ?? ?? 41 56 49 20|0|AVI File|.avi|Audio Video Interleave video format|
|FF FB|0|MP3 File|.mp3|MPEG-1 Layer 3 file without an ID3 tag or with an ID3v1 tag (which is appended at the end of the file)|
|FF F3|0|MP3 File|.mp3|MPEG-1 Layer 3 file without an ID3 tag or with an ID3v1 tag (which is appended at the end of the file)|
|FF F2|0|MP3 File|.mp3|MPEG-1 Layer 3 file without an ID3 tag or with an ID3v1 tag (which is appended at the end of the file)|
|49 44 33|0|MP3 File|.mp3|MP3 file with an ID3v2 container|
|42 4D|0|BMP Image|.bmp .dib|BMP file, a bitmap format used mostly in the Windows world|
|1F 8B|0|GZIP File|.gz .tar.gz|GZIP compressed file|
|FD 37 7A 58 5A 00|0|XZ File|.xz .tar.xz|XZ compression utility using LZMA2 compression|

### Downloads <a name="downloads"></a>

The latest release can be obtained from [https://github.com/akesseler/Plexdata.FileSignature.Analyzer/releases/latest](https://github.com/akesseler/Plexdata.FileSignature.Analyzer/releases/latest).

The main branch can be downloaded as ZIP from [https://github.com/akesseler/Plexdata.FileSignature.Analyzer/archive/master.zip](https://github.com/akesseler/Plexdata.FileSignature.Analyzer/archive/master.zip).

### Documentation <a name="documentation"></a>

The full API documentation is available as Wiki and can be read under [https://github.com/akesseler/Plexdata.FileSignature.Analyzer/wiki](https://github.com/akesseler/Plexdata.FileSignature.Analyzer/wiki).

### Known Issues <a name="issues"></a>

There are some exception that are not (yet) supported. These exceptions are, for example, 
searching from the back, several alternative signatures, multiple offsets within same file, 
respecting byte endianness, and maybe more.

### Visions <a name="visions"></a>

Features listed below might be implemented in later versions:

* Support of multiple signatures per file type.
* Support of multiple offsets per file type.
* Combination of multiple signatures with multiple offsets, such as combine them with an AND or an OR operation.
* Finding a file signature at the end of file.
* Finding repeated file signatures at every n'th byte offset.


