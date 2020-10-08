#### Horizontal Experience and Reputation bars [(Screenshot)](https://cdn.discordapp.com/attachments/593461999569207296/761222135200088094/WoWScrnShot_100120_164143.jpg)
```lua
local frame = CreateFrame("Frame")
frame:RegisterEvent("PLAYER_LOGIN")
frame:SetScript("OnEvent", function()
	if oUF_Player_Experience then
		oUF_Player_Experience:SetSize(ActionBarAnchor:GetWidth() - 4, 7)
		oUF_Player_Experience:SetPoint("TOPLEFT", ActionBarAnchor, "TOPLEFT", 2, 13)
		oUF_Player_Experience:SetOrientation("Horizontal")
		oUF_Player_Experience.Rested:SetOrientation("Horizontal")
	end
	if oUF_Player_Reputation then
		oUF_Player_Reputation:SetSize(ActionBarAnchor:GetWidth() - 4, 7)
		if oUF_Player_Experience then
			oUF_Player_Reputation:SetPoint("TOPLEFT", oUF_Player_Experience, "TOPLEFT", 0, 14)
		else
			oUF_Player_Reputation:SetPoint("TOPLEFT", ActionBarAnchor, "TOPLEFT", 2, 13)
		end
		oUF_Player_Reputation:SetOrientation("Horizontal")
	end
end)
```
#### Change raid layout depend of class. 

I set Heal layout for paladin and DPS for others classes here, you can edit with your preferences.
```lua
local frame = CreateFrame("Frame")
frame:RegisterEvent("VARIABLES_LOADED")
frame:SetScript("OnEvent", function()
	ShestakUISettings = ShestakUISettings or {}
	if T.class == "PALADIN" then
		ShestakUISettings.RaidLayout = "HEAL"
	else
		ShestakUISettings.RaidLayout = "DPS"
	end
end)
```