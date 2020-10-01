### Change UI fonts ([ShestakUI/Config/Fonts.lua](https://github.com/Shestak/ShestakUI/blob/master/ShestakUI/Config/Fonts.lua))
```
C["font"].stats_font = C.media.normal_font
C["font"].stats_font_style = "OUTLINE"
C["font"].stats_font_size = 12
```

### Change Blizzard fonts ([ShestakUI/Modules/Blizzard/Fonts.lua](https://github.com/Shestak/ShestakUI/blob/master/ShestakUI/Modules/Blizzard/Fonts.lua))
```
local frame = CreateFrame("Frame")
frame:RegisterEvent("PLAYER_LOGIN")
frame:SetScript("OnEvent", function()
	GameTooltipHeader:SetFont(C.media.normal_font, 14)
	Tooltip_Small:SetFont(C.media.normal_font, 10)
	ChatBubbleFont:SetFont(C.media.normal_font, 13)
end)
```