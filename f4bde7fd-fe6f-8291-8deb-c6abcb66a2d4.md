# SettingsWriter(*TSettings*).Write Method (String, *TSettings*)
 

Writes data into a settings file referenced by *filename* using default options.

**Namespace:**&nbsp;<a href="e7b549b1-1274-08e0-1e3b-2ee7cbe67fb3">Plexdata.Utilities.Settings.Processing</a><br />**Assembly:**&nbsp;Plexdata.Settings.Serialization (in Plexdata.Settings.Serialization.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public void Write(
	string filename,
	TSettings settings
)
```


#### Parameters
&nbsp;<dl><dt>filename</dt><dd>Type: <a href="https://docs.microsoft.com/dotnet/api/system.string" target="_blank">System.String</a><br />The fully qualified path of the settings file to write.</dd><dt>settings</dt><dd>Type: <a href="a20bcbea-017d-7df3-342e-90955e71c393">*TSettings*</a><br />An instance of *TSettings* to be written into a settings file.</dd></dl>

#### Implements
<a href="826342a8-7997-b06c-73b6-65145c5b9843">ISettingsWriter(TSettings).Write(String, TSettings)</a><br />

## Remarks
In contrast to <a href="d1cfdec5-fa1b-c2b2-2482-2cd493652b09">Write(TSettings)</a> this method takes provided filename as is. All other information are taken from default options.

## See Also


#### Reference
<a href="a20bcbea-017d-7df3-342e-90955e71c393">SettingsWriter(TSettings) Class</a><br /><a href="eb726dee-eaf8-144c-e07f-930c153e8fce">Write Overload</a><br /><a href="e7b549b1-1274-08e0-1e3b-2ee7cbe67fb3">Plexdata.Utilities.Settings.Processing Namespace</a><br />