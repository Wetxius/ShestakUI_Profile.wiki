#### Change Blizzard CVar  
I set loot under mouse here. It's only example how it working.
```lua
local frame = CreateFrame("Frame")
frame:RegisterEvent("PLAYER_LOGIN")
frame:SetScript("OnEvent", function()
	SetCVar("lootUnderMouse", 1)
end)
```
#### Move gold datatext left from location [(Screenshot)](https://cdn.discordapp.com/attachments/593461999569207296/772864538407338014/WoWScrnShot_110220_194642.jpg)
```lua
local frame = CreateFrame("Frame")
frame:RegisterEvent("PLAYER_ENTERING_WORLD")
frame:SetScript("OnEvent", function()
	LP_Gold:ClearAllPoints()
	LP_Gold:SetPoint("RIGHT", LP_Location, "LEFT", -3, 0)
	LP_Gold:SetParent(LP_Location)
end)
```
#### Wide minimap
```lua
local frame = CreateFrame("Frame")
frame:RegisterEvent("PLAYER_LOGIN")
frame:SetScript("OnEvent", function()
    MinimapAnchor:SetSize(C.minimap.size * 1.4, C.minimap.size)
    Minimap:SetSize(MinimapAnchor:GetWidth(), MinimapAnchor:GetWidth())
end)
```

#### Change size of chat bubbles
Default value is 2, for 10 is minimal backdrop.

```lua
C.skins.bubbles_offset = 10
```
#### Hide Vigor bar
```lua
local frame = CreateFrame("Frame")
frame:RegisterEvent("PLAYER_ENTERING_WORLD")
frame:SetScript("OnEvent", function()
    local frame = VigotBar or VigorBar
    if frame then
        frame:Kill()
    end
end)
```
#### Change datatext coords style as x.xx, y.yy
```lua
local oldfunction = T.PostCreateUnitFrames or function() end
T.PostCreateUnitFrames = function(self, unit)
    LPSTAT_CONFIG.Coords.fmt = "%.2f,%.2f"
    oldfunction(self, unit)
end
```