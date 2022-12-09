#### Target glow for raidframe [(Screenshot)](http://i.prntscr.com/nibW_KMZTCuLeH0kHtknUg.jpg)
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

#### Portraits on health. [(Screenshot)](https://cdn.discordapp.com/attachments/593461999569207296/766689463610245150/WoWScrnShot_101620_184854.jpg) 
<details>

```lua
C.unitframe.portrait_enable = true
local frame = CreateFrame("Frame")
frame:RegisterEvent("PLAYER_LOGIN")
frame:SetScript("OnEvent", function()
    local healthTex = oUF_Player_Health:GetStatusBarTexture()
    oUF_Player_Portrait:ClearAllPoints()
    oUF_Player_Portrait:SetPoint("TOPLEFT", healthTex, "TOPLEFT", 0, 0)
    oUF_Player_Portrait:SetPoint("BOTTOMRIGHT", healthTex, "BOTTOMRIGHT", 0, 1)
    oUF_Player_Portrait:SetFrameLevel(oUF_Player_Health:GetFrameLevel())
    oUF_Player_Portrait.backdrop:Hide()
    oUF_Player_Portrait:SetAlpha(0.5)

    local healthTex = oUF_Target_Health:GetStatusBarTexture()
    oUF_Target_Portrait:ClearAllPoints()
    oUF_Target_Portrait:SetPoint("TOPLEFT", healthTex, "TOPLEFT", 0, 0)
    oUF_Target_Portrait:SetPoint("BOTTOMRIGHT", healthTex, "BOTTOMRIGHT", 0, 1)
    oUF_Target_Portrait:SetFrameLevel(oUF_Target_Health:GetFrameLevel())
    oUF_Target_Portrait.backdrop:Hide()
    oUF_Target_Portrait:SetAlpha(0.5)

    T_DE_BUFF_BAR_Anchor:SetPoint(C.position.filger.target_bar[1], C.position.filger.target_bar[2], C.position.filger.target_bar[3], C.position.filger.target_bar[4], C.position.filger.target_bar[5])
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
			if Castbar.curTarget then
				Castbar.Text:SetText(Castbar.Text:GetText().." > "..Castbar.curTarget)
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