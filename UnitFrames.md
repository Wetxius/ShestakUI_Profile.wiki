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

#### Horizontal Experience and Reputation bars [(Screenshot)](https://cdn.discordapp.com/attachments/593461999569207296/761222135200088094/WoWScrnShot_100120_164143.jpg)
<details>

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

#### Show target on cast bar for your spells.
<details>

```lua
local CastSent = function (self, event, unit, target, castID, spellID)
	local castbar = self.Castbar
	castbar.curTarget = (target and target ~= "") and target or nil
end

local oldfunction = T.PostCreateUnitFrames or function() end
T.PostCreateUnitFrames = function(self, unit)
	if unit == "player" then
		self:RegisterEvent('UNIT_SPELLCAST_SENT', CastSent, true)
		hooksecurefunc(self.Castbar, "PostCastStart", function(Castbar)
			local text = Castbar.Text:GetText()
			if text and Castbar.curTarget then
				Castbar.Text:SetText(text.." > "..Castbar.curTarget)
			end
		end)
	end
	oldfunction(self, unit)
end
```
</details>

#### Change size for castbars.
<details>

```lua
local oldfunction = T.PostCreateUnitFrames or function() end
T.PostCreateUnitFrames = function(self, unit)
	if unit == "player" then
		local width, height = 258, 16
		self.Castbar:SetSize(width, height)
		self.Castbar.Button:SetSize(height + 4, height + 4)
	elseif unit == "target" then
		local width, height = 258, 16
		self.Castbar:SetSize(width, height)
		self.Castbar.Button:SetSize(height + 4, height + 4)
	end
	oldfunction(self, unit)
end
```
</details>

#### Hide Player power bar
<details>

```lua
local oldfunction = T.PostCreateUnitFrames or function() end
T.PostCreateUnitFrames = function(self, unit)
	if unit == "player" then
		self.Power:SetAlpha(0)
		self.Health:SetHeight(self.Health:GetHeight() + self.Power:GetHeight() + 1)
	end
	oldfunction(self, unit)
end
```
</details>

#### Hide Leader/Assistant and Role icons on player frame
<details>

```lua
local oldfunction = T.PostCreateUnitFrames or function() end
T.PostCreateUnitFrames = function(self, unit)
	if unit == "player" then
		self.LeaderIndicator:SetAlpha(0)
		self.AssistantIndicator:SetAlpha(0)
		self.GroupRoleIndicator:SetAlpha(0)
	end
	oldfunction(self, unit)
end
```
</details>

#### Hide mana/power bar on frame like focus and target of target
<details>

```lua
local oldfunction = T.PostCreateUnitFrames or function() end
T.PostCreateUnitFrames = function(self, unit)
    if unit == "focus" or unit == "targettarget" then
        self.Power:SetAlpha(0)
        self.Health:SetHeight(self.Health:GetHeight() + self.Power:GetHeight() + 1)
    end
    oldfunction(self, unit)
end
```
</details>

#### Completely hide player and target castbar
<details>

```lua
local oldfunction = T.PostCreateUnitFrames or function() end
T.PostCreateUnitFrames = function(self, unit)
    if unit == "focustarget" then
        self:SetAlpha(0)
        self:ClearAllPoints()
        self:SetPoint("TOP", UIParent, "TOP", 0, 300)
    end
    oldfunction(self, unit)
end

local oldfunction = T.PostCreateUnitFrames or function() end
T.PostCreateUnitFrames = function(self, unit)
    if unit == "player" or unit == "target" then
        self.Castbar:SetAlpha(0)
        self.Castbar:ClearAllPoints()
        self.Castbar:SetPoint("TOP", UIParent, "TOP", 0, 300)
    end
    oldfunction(self, unit)
end
```
</details>

#### Player debuff under the player buff on the top right corner of the screen
<details>

```lua
local oldfunction = T.PostCreateUnitFrames or function() end
T.PostCreateUnitFrames = function(self, unit)
    if unit == "player" then
        self.Debuffs:ClearAllPoints()
        self.Debuffs:SetPoint("TOPRIGHT", UIParent, "TOPRIGHT", -21, -41)
        self.Debuffs.SetPoint = T.dummy
        self.Debuffs:SetHeight(60)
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

#### Short health and power for player [(Screenshot)](https://user-images.githubusercontent.com/1249672/209471120-06ee9081-82aa-4321-b8d5-8d832eda222d.png)
<details>

```lua
local oldfunction = T.PostCreateUnitFrames or function() end
T.PostCreateUnitFrames = function(self, unit)
	hooksecurefunc(self.Health, "PostUpdate", function(health, unit, min, max)
		if unit ~= "player" then return end
		if min ~= max then
			if not C.unitframe.show_total_value then
				if C.unitframe.color_value == true then
					health.value:SetFormattedText("%s - %d%%", T.ShortValue(min), floor(min / max * 100))
					local r, g, b = T.oUF:ColorGradient(min, max, 0.69, 0.31, 0.31, 0.65, 0.63, 0.35, 0.33, 0.59, 0.33)
					health.value:SetTextColor(r, g, b)
				else
					health.value:SetFormattedText("%s - %d%%", T.ShortValue(min), floor(min / max * 100))
					health.value:SetTextColor(1, 1, 1)
				end
			end
		else
			if C.unitframe.color_value == true then
				health.value:SetText(T.ShortValue(max))
				health.value:SetTextColor(0.33, 0.59, 0.33)
			else
				health.value:SetText(T.ShortValue(max))
				health.value:SetTextColor(1, 1, 1)
			end
		end
	end)

	hooksecurefunc(self.Power, "PostUpdate", function(power, unit, cur, _, max)
		if unit ~= "player" then return end
		local pType, pToken = UnitPowerType(unit)
		if cur ~= max then
			if pType == 0 and pToken ~= "POWER_TYPE_DINO_SONIC" then
				if not C.unitframe.show_total_value then
					if C.unitframe.color_value == true then
						power.value:SetFormattedText("%s - %d%%", T.ShortValue(max - (max - cur)), floor(cur / max * 100))
					else
						power.value:SetFormattedText("%s - %d%%", T.ShortValue(max - (max - cur)), floor(cur / max * 100))
						power.value:SetTextColor(1, 1, 1)
					end
				end
			end
		else
			if C.unitframe.color_value == true then
				power.value:SetText(T.ShortValue(cur))
			else
				power.value:SetText(T.ShortValue(cur))
				power.value:SetTextColor(1, 1, 1)
			end
		end
	end)

	oldfunction(self, unit)
end
```
</details>

#### Show mana only for healer [(Screenshot)](https://user-images.githubusercontent.com/1249672/210347737-c89ea58b-6384-47ff-8f33-675ee0d3db48.png)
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



##### _Outdated_
<details>

#### Hide focus cast icon
<details>

```lua
local oldfunction = T.PostCreateUnitFrames or function() end
T.PostCreateUnitFrames = function(self, unit)
    if unit == "focus" then
        self.Castbar.Button:SetAlpha(0)
    end
    oldfunction(self, unit)
end
```
</details>

#### Focus cast as bar [(Screenshot)](https://user-images.githubusercontent.com/1249672/225913845-bffcc07e-4712-435b-8707-592090c57193.png)
<details>

```lua
local oldfunction = T.PostCreateUnitFrames or function() end
T.PostCreateUnitFrames = function(self, unit)
    if unit == "focus" then
		self.Castbar:ClearAllPoints()
		self.Castbar:SetPoint("TOP", self.Castbar.Icon, "BOTTOM", 0, -7)
		self.Castbar:SetWidth(C.unitframe.castbar_width - 40)
		self.Castbar:SetHeight(C.unitframe.castbar_height)

		self.Castbar.Button:SetSize(self.Castbar:GetHeight() + 20, self.Castbar:GetHeight() + 20)

		self.Castbar.Time:ClearAllPoints()
		self.Castbar.Time:SetPoint("RIGHT", self.Castbar, "RIGHT", -2, 0)
		self.Castbar.Time:SetFont(C.font.unit_frames_font, C.font.unit_frames_font_size, C.font.unit_frames_font_style)

		self.Castbar.Time2:ClearAllPoints()
		self.Castbar.Time2:SetPoint("RIGHT", self.Castbar.Time, "LEFT", -2, 0)
		self.Castbar.Time2:SetFont(C.font.unit_frames_font, C.font.unit_frames_font_size, C.font.unit_frames_font_style)

		self.Castbar.Text = T.SetFontString(self.Castbar, C.font.unit_frames_font, C.font.unit_frames_font_size, C.font.unit_frames_font_style)
		self.Castbar.Text:SetPoint("LEFT", self.Castbar, "LEFT", 2, 0)
		self.Castbar.Text:SetTextColor(1, 1, 1)
		self.Castbar.Text:SetJustifyH("LEFT")
		self.Castbar.Text:SetWordWrap(false)
		self.Castbar.Text:SetWidth(self.Castbar:GetWidth() - 50)
    end
    oldfunction(self, unit)
end
```
</details>
</details>