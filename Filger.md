#### Add spell to Filger
First argument is category where you want to add spell. It's calling "Name" in our [filters](https://github.com/Shestak/ShestakUI/blob/master/ShestakUI/Config/Filters/FilgerSpells.lua#L22).  
Second argument is info about [spell](https://github.com/Shestak/ShestakUI/blob/master/ShestakUI/Config/Filters/FilgerSpells.lua#L31).  
Below examples how add proc and cooldown icons.  
```lua
T.CustomFilgerSpell = {
	{"P_BUFF_ICON", {spellID = 316823, unitID = "player", caster = "player", filter = "BUFF"}}, -- Void Ritual
	{"COOLDOWN", {spellID = 313698, filter = "ICD", trigger = "BUFF", duration = 80}}, -- Gift of the Titans
}
```