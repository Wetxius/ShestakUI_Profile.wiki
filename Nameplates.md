#### Show target of cast for nameplates 
```lua
C.nameplate.show_castbar_name = true
local oldfunction = T.PostCreateNameplates or function() end
T.PostCreateNameplates = function(self, unit)
    hooksecurefunc(self.Castbar, "PostCastStart", function(Castbar, unit)
        local target = UnitName(unit.."target")
        if target then
            Castbar.Text:SetText("> "..target)
        end
    end)
    oldfunction(self, unit)
end
```
#### Show glow texture for your target on nameplates [(Screenshot)](https://cdn.discordapp.com/attachments/593461999569207296/772858228463632394/WoWScrnShot_110220_192143.jpg)
```lua
local oldfunction = T.PostCreateNameplates or function() end
local function UpdateTargetGlow(self)
	if UnitIsUnit(self.unit, "target") and not UnitIsUnit(self.unit, "player") then
		self.highlight:Show()
	else
		self.highlight:Hide()
	end
end

T.PostCreateNameplates = function(self, unit)
	local highlight = self:CreateTexture(nil, "OVERLAY")
	highlight:SetPoint("TOPLEFT", -10 * T.noscalemult, 6 * T.noscalemult)
	highlight:SetPoint("BOTTOMRIGHT", 10 * T.noscalemult, -6 * T.noscalemult)
	highlight:SetTexture(C.media.highlight)
	highlight:SetBlendMode("ADD")
	highlight:Hide()
	self.highlight = highlight
	table.insert(self.__elements, UpdateTargetGlow)
	self:RegisterEvent("PLAYER_TARGET_CHANGED", UpdateTargetGlow, true)

	oldfunction(self, unit)
end
```