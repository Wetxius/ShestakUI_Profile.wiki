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

Second variant apply class color
<details>

```lua
C.nameplate.show_castbar_name = true
local oldfunction = T.PostCreateNameplates or function() end
T.PostCreateNameplates = function(self, unit)
	hooksecurefunc(self.Castbar, "PostCastStart", function(Castbar, unit)
		local target = UnitName(unit.."target")
		if target then
			Castbar.Text:SetText("> "..target)

			local _, class = UnitClass(unit.."target")
			local color = (CUSTOM_CLASS_COLORS or RAID_CLASS_COLORS)[class]
			if color then
				Castbar.Text:SetTextColor(color.r, color.g, color.b)
			else
				Castbar.Text:SetTextColor(1, 1, 1)
			end
		end
	end)
	oldfunction(self, unit)
end
```
</details>

Third variant to show red color of casting on you
<details>

```lua
C.nameplate.show_castbar_name = true
local oldfunction = T.PostCreateNameplates or function() end
T.PostCreateNameplates = function(self, unit)
	hooksecurefunc(self.Castbar, "PostCastStart", function(Castbar, unit)
		local target = UnitName(unit.."target")
		if target and target ~= "" then
			Castbar.Text:SetText("> "..target)
			if target == T.name then
				Castbar.Text:SetTextColor(0.8, 0.2, 0.2)
			else
				Castbar.Text:SetTextColor(1, 1, 1)
			end
		end
	end)
	oldfunction(self, unit)
end
```
</details>

#### Auras in the middle on nameplates [(Screenshot)](https://user-images.githubusercontent.com/1249672/210262637-3f97a13a-cf1f-4fcb-9da0-4491a6690ebe.png)

<details>

```lua
local oldfunction = T.PostCreateNameplates or function() end
T.PostCreateNameplates = function(self, unit)
	if C.nameplate.track_debuffs == true or C.nameplate.track_buffs == true then
		self.Auras:SetSize(C.nameplate.width * T.noscalemult, C.nameplate.auras_size)

		local function SetPosition(element)
			local num = #element.sortedBuffs + #element.sortedDebuffs
			local size = element.width or element.size

			for i = 1, num do
				local button = element[i]
				if not button then break end

				if i == 1 then
					button:SetPoint("CENTER", -(((size + element.spacing) * (num - 1)) / 2), 0)
				else
					button:SetPoint("LEFT", element[i-1], "RIGHT", element.spacing, 0)
				end
			end
		end
		self.Auras.SetPosition = SetPosition
	end
	oldfunction(self, unit)
end
```
</details>

#### Auras in the form of a rectangle. [(Screenshot)](https://user-images.githubusercontent.com/1249672/210262799-07352546-87b1-4815-a759-2a12db8f8f7d.png)

<details>

```lua
local oldfunction = T.PostCreateNameplates or function() end
T.PostCreateNameplates = function(self, unit)
	if C.nameplate.track_debuffs == true or C.nameplate.track_buffs == true then
		self.Auras.width = C.nameplate.auras_size * T.noscalemult - 3
		self.Auras.height = C.nameplate.auras_size / 1.4 * T.noscalemult - 3

	end
	oldfunction(self, unit)
end
```
</details>