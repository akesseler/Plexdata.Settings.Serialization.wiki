# SettingsWriter(*TSettings*).TryWrite Method (ISettingsOptions, StreamWriter, *TSettings*)
 

Tries writing data into a settings file referenced by *writer* using provided options.

**Namespace:**&nbsp;<a href="e7b549b1-1274-08e0-1e3b-2ee7cbe67fb3">Plexdata.Utilities.Settings.Processing</a><br />**Assembly:**&nbsp;Plexdata.Settings.Serialization (in Plexdata.Settings.Serialization.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public bool TryWrite(
	ISettingsOptions options,
	StreamWriter writer,
	TSettings settings
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="1b373f33-c5c9-3561-11e8-5aba8822a563">Plexdata.Utilities.Settings.ISettingsOptions</a><br />The options to be used.</dd><dt>writer</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.io.streamwriter" target="_blank">System.IO.StreamWriter</a><br />An instance of <a href="https://docs.microsoft.com/dotnet/api/system.io.streamwriter" target="_blank">StreamWriter</a> to write settings data into.</dd><dt>settings</dt><dd>Type: <a href="a20bcbea-017d-7df3-342e-90955e71c393">*TSettings*</a><br />An instance of *TSettings* to be written into a settings file.</dd></dl>

#### Return Value
Type: <a href="https://docs.microsoft.com/dotnet/api/system.boolean" target="_blank">Boolean</a><br />True, if writing settings data was successful and false otherwise.

#### Implements
<a href="e761ee14-6bc0-8dee-10ba-12a479766d5c">ISettingsWriter(TSettings).TryWrite(ISettingsOptions, StreamWriter, TSettings)</a><br />

## Remarks
All necessary information to write settings data are taken from provided options.

## See Also


#### Reference
<a href="a20bcbea-017d-7df3-342e-90955e71c393">SettingsWriter(TSettings) Class</a><br /><a href="132811bc-c2ad-56b5-7e3b-83663e511679">TryWrite Overload</a><br /><a href="e7b549b1-1274-08e0-1e3b-2ee7cbe67fb3">Plexdata.Utilities.Settings.Processing Namespace</a><br />