# SettingsReader(*TSettings*).TryRead Method (ISettingsOptions, StreamReader, *TSettings*)
 

Tries reading data from a settings file referenced by *reader* using provided options.

**Namespace:**&nbsp;<a href="e7b549b1-1274-08e0-1e3b-2ee7cbe67fb3">Plexdata.Utilities.Settings.Processing</a><br />**Assembly:**&nbsp;Plexdata.Settings.Serialization (in Plexdata.Settings.Serialization.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public bool TryRead(
	ISettingsOptions options,
	StreamReader reader,
	out TSettings settings
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="1b373f33-c5c9-3561-11e8-5aba8822a563">Plexdata.Utilities.Settings.ISettingsOptions</a><br />The options to be used.</dd><dt>reader</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.io.streamreader" target="_blank">System.IO.StreamReader</a><br />An instance of <a href="https://docs.microsoft.com/dotnet/api/system.io.streamreader" target="_blank">StreamReader</a> to read settings data from.</dd><dt>settings</dt><dd>Type: <a href="738f62c0-7d02-d0a0-ee30-629c20bfc34a">*TSettings*</a><br />An instance of *TSettings* if reading file data was successful.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a><br />True if reading settings data was successful and value of *settings* is not null, otherwise false.

#### Implements
<a href="c282c2bf-988a-4e63-5ce6-990f708c20ad">ISettingsReader(TSettings).TryRead(ISettingsOptions, StreamReader, TSettings)</a><br />

## Remarks
The instance of <a href="https://docs.microsoft.com/dotnet/api/system.io.streamreader" target="_blank">StreamReader</a> should contain readable settings data. All other information are taken from provided options.

## See Also


#### Reference
<a href="738f62c0-7d02-d0a0-ee30-629c20bfc34a">SettingsReader(TSettings) Class</a><br /><a href="e3539054-6ae9-20be-6519-df3921cde0b9">TryRead Overload</a><br /><a href="e7b549b1-1274-08e0-1e3b-2ee7cbe67fb3">Plexdata.Utilities.Settings.Processing Namespace</a><br />