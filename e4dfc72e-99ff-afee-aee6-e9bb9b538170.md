# ISettingsReader(*TSettings*).Read Method (String)
 

Reads data from a settings file referenced by *filename* using default options.

**Namespace:**&nbsp;<a href="a6f0587b-6e2c-8177-d9ef-a17e17fd05fd">Plexdata.Utilities.Settings</a><br />**Assembly:**&nbsp;Plexdata.Settings.Serialization (in Plexdata.Settings.Serialization.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
TSettings Read(
	string filename
)
```


#### Parameters
&nbsp;<dl><dt>filename</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The fully qualified path of the settings file to read.</dd></dl>

#### Return Value
Type: <a href="851e984b-2112-2a06-b879-7d0ab798a4c1">*TSettings*</a><br />An instance of *TSettings* if reading file data was successful. An exception is thrown in any other case.

## Remarks
In contrast to <a href="a67007b2-88eb-c4b5-a30d-3bdde9f1f143">Read()</a> this method takes provided filename as is. All other information are taken from default options.

## See Also


#### Reference
<a href="851e984b-2112-2a06-b879-7d0ab798a4c1">ISettingsReader(TSettings) Interface</a><br /><a href="40bbb2e3-2c8a-e935-7c86-34b9e0ecafcc">Read Overload</a><br /><a href="a6f0587b-6e2c-8177-d9ef-a17e17fd05fd">Plexdata.Utilities.Settings Namespace</a><br />