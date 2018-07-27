# LibDualSpec-1.0
 Adds dual spec support to individual AceDB-3.0 databases






<table width="100%">
<tr>
	<th colspan="2" align="left">Embedded methods</th>
</tr>
<tr>
	<td><a href="#mixinisdualspecenabled-">mixin:IsDualSpecEnabled ()</a></td>
	<td>Get dual spec feature status.</td>
</tr>
<tr>
	<td><a href="#mixinsetdualspecenabled-enabled">mixin:SetDualSpecEnabled (enabled)</a></td>
	<td>Enable/disabled dual spec feature.</td>
</tr>
<tr>
	<td><a href="#mixingetdualspecprofile-spec">mixin:GetDualSpecProfile (spec)</a></td>
	<td>Get the profile assigned to a specialization.</td>
</tr>
<tr>
	<td><a href="#mixinsetdualspecprofile-profilename-spec">mixin:SetDualSpecProfile (profileName, spec)</a></td>
	<td>Set the profile assigned to a specialization.</td>
</tr>
<tr>
	<td><a href="#mixincheckdualspecstate-">mixin:CheckDualSpecState ()</a></td>
	<td>Check if a profile swap should occur.</td>
</tr>
</table>

<table width="100%">
<tr>
	<th colspan="2" align="left">Library methods</th>
</tr>
<tr>
	<td><a href="#libenhancedatabase-target-name">lib:EnhanceDatabase (target, name)</a></td>
	<td>Embed dual spec feature into an existing AceDB-3.0 database.</td>
</tr>
<tr>
	<td><a href="#libenhanceoptions-optiontable-target">lib:EnhanceOptions (optionTable, target)</a></td>
	<td>Embed dual spec options into an existing AceDBOptions-3.0 option table.</td>
</tr>
<tr>
	<td><a href="#libiteratedatabases-">lib:IterateDatabases ()</a></td>
	<td>Iterate through enhanced AceDB3.0 instances.</td>
</tr>
</table>


# Embedded methods

### mixin:IsDualSpecEnabled ()

Get dual spec feature status.


**Returns:**

 -  (boolean) true is dual spec feature enabled.

---

### mixin:SetDualSpecEnabled (enabled)

Enable/disabled dual spec feature.

**Parameters:**

 - `enabled`:  (boolean) true to enable dual spec feature, false to disable it.

---

### mixin:GetDualSpecProfile (spec)

Get the profile assigned to a specialization.
 Defaults to the current profile.


**Parameters:**

 - `spec`:  (number) the specialization index.

**Returns:**

 -  (string) the profile name.

---

### mixin:SetDualSpecProfile (profileName, spec)

Set the profile assigned to a specialization.
 No validation is done to ensure the profile is valid.


**Parameters:**

 - `profileName`:  (string) the profile name to use.
 - `spec`:  (number) the specialization index.

---

### mixin:CheckDualSpecState ()

Check if a profile swap should occur.
 There is normally no reason to call this method directly as LibDualSpec
 takes care of calling it at the appropriate time.



---

# Library methods

### lib:EnhanceDatabase (target, name)

Embed dual spec feature into an existing AceDB-3.0 database.
 LibDualSpec specific methods are added to the instance.


**Parameters:**

 - `target`:  (table) the AceDB-3.0 instance.
 - `name`:  (string) a user-friendly name of the database (best bet is the addon name).

---

### lib:EnhanceOptions (optionTable, target)

Embed dual spec options into an existing AceDBOptions-3.0 option table.

**Parameters:**

 - `optionTable`:  (table) The option table returned by AceDBOptions-3.0.
 - `target`:  (table) The AceDB-3.0 the options operate on.

---

### lib:IterateDatabases ()

Iterate through enhanced AceDB3.0 instances.
 The iterator returns (instance, name) pairs where instance and name are the
 arguments that were provided to lib:EnhanceDatabase.



**Returns:**

 -  Values to be used in a for .. in .. do statement.