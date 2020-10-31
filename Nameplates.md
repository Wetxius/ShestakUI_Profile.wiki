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