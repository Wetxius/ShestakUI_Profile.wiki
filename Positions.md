#### Change UI elements positions ([ShestakUI/Config/Positions.lua](https://github.com/Shestak/ShestakUI/blob/master/ShestakUI/Config/Positions.lua))
```lua
C["position"].raid_cooldown = {"TOPLEFT", UIParent, "TOPLEFT", 300, -14}
C["position"].bag = {"BOTTOMRIGHT", UIParent, "BOTTOMRIGHT", -21, 20}
C["position"].bank = {"BOTTOMLEFT", UIParent, "BOTTOMLEFT", 21, 20}
C["position"].auto_button = {"BOTTOMLEFT", "oUF_Player", "TOPRIGHT", 33, 83}
C["position"].unitframes.arena = {"BOTTOMRIGHT", UIParent, "RIGHT", -55, -70}
```

#### Change UnitFrame position for Healers
<details>

```lua
local frame = CreateFrame("Frame")
frame:RegisterEvent("PLAYER_TALENT_UPDATE")
frame:SetScript("OnEvent", function()
	if T.Role == "Healer" then
		oUF_Player:ClearAllPoints()
		oUF_Player:SetPoint("BOTTOMRIGHT", ActionBarAnchor, "TOPLEFT", 22, 318)
		oUF_Target:ClearAllPoints()
		oUF_Target:SetPoint("BOTTOMLEFT", ActionBarAnchor, "TOPRIGHT", -22,318)
		oUF_Player_Castbar:ClearAllPoints()
		oUF_Player_Castbar:SetPoint("BOTTOM", ActionBarAnchor, "TOP", 0, 426)
	else
		oUF_Player:ClearAllPoints()
		oUF_Player:SetPoint("BOTTOMRIGHT", ActionBarAnchor, "TOPLEFT", -9, 175)
		oUF_Target:ClearAllPoints()
		oUF_Target:SetPoint("BOTTOMLEFT", ActionBarAnchor, "TOPRIGHT", 9, 175)
		oUF_Player_Castbar:ClearAllPoints()
		oUF_Player_Castbar:SetPoint("BOTTOM", ActionBarAnchor, "TOP", 0, 175)
	end
end)
```
</details>