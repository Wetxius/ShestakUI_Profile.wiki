#### Target glow for raidframe
<details>

```lua
local function UpdateSelectedBorder(self)
	if UnitIsUnit(self.unit, "target") then
		self.Glow:Show()
	else
		self.Glow:Hide()
	end
end

local oldfunction = T.PostCreateHealRaidFrames or function() end
T.PostCreateHealRaidFrames = function(self, unit)
	if self:GetAttribute("unitsuffix") ~= "target" then
		self.Glow = CreateFrame("Frame", nil, self, "BackdropTemplate")
		self.Glow:SetBackdrop({edgeFile = [[Interface\AddOns\ShestakUI\Media\Textures\Glow.tga]], edgeSize = 3})
		self.Glow:SetPoint("TOPLEFT", -5, 5)
		self.Glow:SetPoint("BOTTOMRIGHT", 5, -5)
		self.Glow:SetBackdropBorderColor(1, 1, 1)
		self.Glow:SetFrameLevel(0)
		self.Glow:Hide()

		self.Glow:RegisterEvent("PLAYER_TARGET_CHANGED")
		self.Glow:RegisterEvent("GROUP_ROSTER_UPDATE")
		self.Glow:SetScript("OnEvent", function()
			UpdateSelectedBorder(self)
		end)
	end

	oldfunction(self, unit)
end
```
</details>

#### Change raid layout depend of class. 

<details>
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
</details>