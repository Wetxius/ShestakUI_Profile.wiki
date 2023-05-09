#### Swap 1 and 3 action bar  
```lua
local frame = CreateFrame("Frame")
frame:RegisterEvent("PLAYER_ENTERING_WORLD")
frame:SetScript("OnEvent", function()
    C_Timer.After(0.1, function()
        ActionButton1:ClearAllPoints()
        ActionButton1:SetPoint("TOPLEFT", Bar1Holder, 0, 0)
        MultiBarBottomLeftButton1:ClearAllPoints()
        MultiBarBottomLeftButton1:SetPoint("BOTTOM", MultiBarBottomRightButton1, "TOP", 0, C.actionbar.button_space)
        MultiBarBottomRightButton1:ClearAllPoints()
        MultiBarBottomRightButton1:SetPoint("BOTTOMLEFT", Bar1Holder, 0, 0)
    end)
end)
```

#### Hide all bars in combat  
```lua
local f = CreateFrame("Frame")
f:RegisterEvent("PLAYER_ENTERING_WORLD")
f:SetScript("OnEvent", function()
	if ActionBarAnchor then RegisterStateDriver(ActionBarAnchor, "visibility", "[combat] hide; show") end
	if RightActionBarAnchor then RegisterStateDriver(RightActionBarAnchor, "visibility", "[combat] hide; show") end
	if StanceBarAnchor then RegisterStateDriver(StanceBarAnchor, "visibility", "[combat] hide; show") end
	if PetActionBarAnchor then RegisterStateDriver(PetActionBarAnchor, "visibility", "[combat] hide; show") end
	if SplitBarLeft then RegisterStateDriver(SplitBarLeft, "visibility", "[combat] hide; show") end
	if SplitBarRight then RegisterStateDriver(SplitBarRight, "visibility", "[combat] hide; show") end
	if Bar5Holder then RegisterStateDriver(Bar5Holder, "visibility", "[combat] hide; show") end
	if Bar6Holder then RegisterStateDriver(Bar6Holder, "visibility", "[combat] hide; show") end
	if Bar7Holder and C.actionbar.bar7_enable then RegisterStateDriver(Bar7Holder, "visibility", "[combat] hide; show") end
	if Bar8Holder and C.actionbar.bar8_enable then RegisterStateDriver(Bar8Holder, "visibility", "[combat] hide; show") end
end)
```