#### Change UI fonts ([ShestakUI/Config/Fonts.lua](https://github.com/Shestak/ShestakUI/blob/master/ShestakUI/Config/Fonts.lua))
Our default Pixel font is [Bitmap](https://en.wikipedia.org/wiki/Computer_font#Bitmap_fonts). It's look perfect only the height a multiple of 8 (8, 16, 24, 32, etc), if you set it to 12 it will look ugly. Keep this in mind.  
Note: use "MONOCHROMEOUTLINE" only for pixel font. For normal font, instead of it use "OUTLINE".
```lua
C["font"].stats_font = C.media.normal_font
C["font"].stats_font_style = "OUTLINE"
C["font"].stats_font_size = 12
```

#### Change Blizzard fonts ([ShestakUI/Modules/Blizzard/Fonts.lua](https://github.com/Shestak/ShestakUI/blob/master/ShestakUI/Modules/Blizzard/Fonts.lua))
```lua
local frame = CreateFrame("Frame")
frame:RegisterEvent("PLAYER_LOGIN")
frame:SetScript("OnEvent", function()
	GameTooltipHeader:SetFont(C.media.normal_font, 14)
	Tooltip_Small:SetFont(C.media.normal_font, 10)
	ChatBubbleFont:SetFont(C.media.normal_font, 13)
end)
```

#### Change Blizzard name NPC font
Use your font path 
```lua
UNIT_NAME_FONT = [[Interface\AddOns\Media_ShestakUI\Media\Fonts\Pepsi.otf]]
```

#### Replace class color names with white
```lua
local oldfunction = T.PostCreateUnitFrames or function() end
T.PostCreateUnitFrames = function(self, unit)
	T.oUF.Tags.Methods["GetNameColor"] = function(unit) end
	T.oUF.Tags.Methods["NameplateNameColor"] = function(unit) end
	oldfunction(self, unit)
end
```