#### Target glow for raidframe
<details>

```lua
local function UpdateSelectedBorder(self)
	if T.unitIsUnit(self.__unit, "target") then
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

#### Show power bar (mana) only for healer [(Screenshot)](https://user-images.githubusercontent.com/1249672/210347737-c89ea58b-6384-47ff-8f33-675ee0d3db48.png)
<details>

```lua
-- For Heal layout
local oldfunction = T.PostCreateHealRaidFrames or function() end
T.PostCreateHealRaidFrames = function(self, unit)
	local suffix = self:GetAttribute("unitsuffix")
	if not (suffix == "pet" or (suffix == "target" and unit ~= "tank")) then
		local frame = CreateFrame("Frame")
		frame:RegisterEvent("PLAYER_ENTERING_WORLD")
		frame:RegisterEvent("GROUP_ROSTER_UPDATE")
		frame:SetScript("OnEvent", function()
			local role = UnitGroupRolesAssigned(self.unit)
			if role == "HEALER" then
				self.Power:SetAlpha(1)
				if unit == "party" then
					self.Health:SetPoint("BOTTOMLEFT", self, "BOTTOMLEFT", 0, C.raidframe.heal_party_power_height > 0 and C.raidframe.heal_party_power_height + 1 or 0)
					self.Health:SetPoint("BOTTOMRIGHT", self, "BOTTOMRIGHT", 0, C.raidframe.heal_party_power_height > 0 and C.raidframe.heal_party_power_height + 1 or 0)
				else
					self.Health:SetPoint("BOTTOMLEFT", self, "BOTTOMLEFT", 0, C.raidframe.heal_raid_power_height > 0 and C.raidframe.heal_raid_power_height + 1 or 0)
					self.Health:SetPoint("BOTTOMRIGHT", self, "BOTTOMRIGHT", 0, C.raidframe.heal_raid_power_height > 0 and C.raidframe.heal_raid_power_height + 1 or 0)
				end
			else
				self.Power:SetAlpha(0)
				self.Health:SetPoint("BOTTOMLEFT", self, "BOTTOMLEFT", 0, 0)
				self.Health:SetPoint("BOTTOMRIGHT", self, "BOTTOMRIGHT", 0, 0)
			end
		end)
	end
	oldfunction(self, unit)
end
```
```lua
-- For DPS layout
local oldfunction = T.PostCreateDPSRaidFrames or function() end
T.PostCreateDPSRaidFrames = function(self, unit)
	local party_height = C.raidframe.dps_party_height + T.extraHeight
	local party_power_height = C.raidframe.dps_party_power_height + C.unitframe.extra_power_height
	local raid_height = C.raidframe.dps_raid_height
	local raid_power_height = C.raidframe.dps_raid_power_height

	local suffix = self:GetAttribute("unitsuffix")
	if not (suffix == "pet" or (suffix == "target" and unit ~= "tank")) then
		local frame = CreateFrame("Frame")
		frame:RegisterEvent("PLAYER_ENTERING_WORLD")
		frame:RegisterEvent("GROUP_ROSTER_UPDATE")
		frame:SetScript("OnEvent", function()
			local role = UnitGroupRolesAssigned(self.unit)
			if role == "HEALER" then
				self.Power:SetAlpha(1)
				if unit == "party" then
					self.Health:SetHeight(party_height - party_power_height - (party_power_height > 0 and 1 or 0))
				else
					self.Health:SetHeight(raid_height - raid_power_height - (raid_power_height > 0 and 1 or 0))
				end
			else
				self.Power:SetAlpha(0)
				if unit == "party" then
					self.Health:SetHeight(party_height)
				else
					self.Health:SetHeight(raid_height)
				end
			end
		end)
	end
	oldfunction(self, unit)
end
```
</details>

#### Show drinking as raid buff [(Screenshot)](https://user-images.githubusercontent.com/1249672/209460671-04887c13-c095-4097-aaa5-50bb8f23f911.png)
<details>

```lua
local frame = CreateFrame("Frame")
frame:RegisterEvent("PLAYER_LOGIN")
frame:SetScript("OnEvent", function()
	tinsert(T.RaidBuffs["ALL"], {308433, "RIGHT", {0, 0.5, 1}, true})	-- Food & Drink
	tinsert(T.RaidBuffs["ALL"], {118358, "RIGHT", {0, 0.5, 1}, true})	-- Drink
	tinsert(T.RaidBuffs["ALL"], {167152, "RIGHT", {0, 0.5, 1}, true})	-- Refreshment [Mage Food]
end)
```
</details>

#### Button to hide raid frames in DPS layout (top left mouseover)
<details>

```lua
local frame = CreateFrame("Frame")
frame:RegisterEvent("PLAYER_LOGIN")
frame:SetScript("OnEvent", function()
	local show = false
	SlashCmdList.HideRaidMODE = function()
		if show == false then
			if oUF_RaidDPS1 then
				for i = 1, C.raidframe.raid_groups do
					_G["oUF_RaidDPS"..i]:SetAlpha(0)
				end
				if oUF_MainTank then
					oUF_MainTank:SetAlpha(0)
				end
			end
			show = true
		else
			if oUF_RaidDPS1 then
				for i = 1, C.raidframe.raid_groups do
					_G["oUF_RaidDPS"..i]:SetAlpha(1)
				end
				if oUF_MainTank then
					oUF_MainTank:SetAlpha(1)
				end
			end
			show = false
		end

	end
	SLASH_HIDERAIDMODE1 = "/hideraid"

	local HideRaid = CreateFrame("Button", "HideRaidMode", UIParent)
	HideRaid:SetTemplate("ClassColor")
	HideRaid:SetPoint("TOPLEFT", UIParent, "TOPLEFT", 0, 0)
	HideRaid:SetSize(19, 19)
	HideRaid:SetAlpha(0)
	HideRaid:Hide()

	HideRaid.t = HideRaid:CreateTexture(nil, "OVERLAY")
	HideRaid.t:SetTexture("Interface\\Icons\\inv_misc_spyglass_03")
	HideRaid.t:SetTexCoord(0.1, 0.9, 0.1, 0.9)
	HideRaid.t:SetPoint("TOPLEFT", HideRaid, 2, -2)
	HideRaid.t:SetPoint("BOTTOMRIGHT", HideRaid, -2, 2)

	HideRaid:SetScript("OnClick", function()
		if oUF_RaidDPS1 and oUF_RaidDPS1:IsShown() then
			SlashCmdList.HideRaidMODE()
		end
	end)

	HideRaid:SetScript("OnEnter", function()
		if oUF_RaidDPS1 and oUF_RaidDPS1:IsShown() then
			HideRaid:FadeIn()
		end
	end)

	HideRaid:SetScript("OnLeave", function()
		HideRaid:FadeOut()
	end)

	if C.unitframe.enable == true and C.raidframe.layout == "DPS" then
		HideRaid:Show()
	end
end)
```
</details>
