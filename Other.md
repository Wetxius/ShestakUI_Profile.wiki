#### Hide Bottom classcolor line
```lua
local frame = CreateFrame("Frame")
frame:RegisterEvent("PLAYER_LOGIN")
frame:SetScript("OnEvent", function()
	BottomPanel:Hide()
end)
```

#### Change Blizzard CVar  
I set loot under mouse here. It's only example how it working.
```lua
local frame = CreateFrame("Frame")
frame:RegisterEvent("PLAYER_LOGIN")
frame:SetScript("OnEvent", function()
	SetCVar("lootUnderMouse", 1)
end)
```