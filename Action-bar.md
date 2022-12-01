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