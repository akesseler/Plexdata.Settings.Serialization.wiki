# SettingsReader(*TSettings*).Read Method (ISettingsOptions)
 

Reads data from a settings file using provided options.

**Namespace:**&nbsp;<a href="e7b549b1-1274-08e0-1e3b-2ee7cbe67fb3">Plexdata.Utilities.Settings.Processing</a><br />**Assembly:**&nbsp;Plexdata.Settings.Serialization (in Plexdata.Settings.Serialization.dll) Version: 1.0.0

## Syntax

**C#**<br />
``` C#
public TSettings Read(
	ISettingsOptions options
)
```


#### Parameters
&nbsp;<dl><dt>options</dt><dd>Type: <a href="1b373f33-c5c9-3561-11e8-5aba8822a563">Plexdata.Utilities.Settings.ISettingsOptions</a><br />The options to be used.</dd></dl>

#### Return Value
Type: <a href="738f62c0-7d02-d0a0-ee30-629c20bfc34a">*TSettings*</a><br />An instance of *TSettings* if reading file data was successful. An exception is thrown in any other case.

#### Implements
<a href="1d06d000-0e44-d2b4-1242-bc0c1476fcf4">ISettingsReader(TSettings).Read(ISettingsOptions)</a><br />

## Remarks
The name of the settings file is fetched from provided options.

## See Also


#### Reference
<a href="738f62c0-7d02-d0a0-ee30-629c20bfc34a">SettingsReader(TSettings) Class</a><br /><a href="ad8ed1a1-3ba9-65f2-0d2b-fab7e5b5ab7d">Read Overload</a><br /><a href="e7b549b1-1274-08e0-1e3b-2ee7cbe67fb3">Plexdata.Utilities.Settings.Processing Namespace</a><br />