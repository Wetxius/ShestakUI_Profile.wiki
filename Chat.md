#### Hard-set chat size for all existing windows
```lua
local frame = CreateFrame("Frame")
frame:RegisterEvent("PLAYER_LOGIN")
frame:SetScript("OnEvent", function()
	local size = 13
	for i = 1, NUM_CHAT_WINDOWS do
		local frame = _G[format("ChatFrame%s", i)]
		FCF_SetChatWindowFontSize(nil, frame, size)
	end
end)
```
#### Mouseover background for chat.
```lua
C.chat.tabs_mouseover = true
C.chat.background = true
local frame = CreateFrame("Frame")
frame:RegisterEvent("PLAYER_LOGIN")
frame:SetScript("OnEvent", function()
    local alpha = 0.6
    ChatBackground:SetAlpha(0)
    ChatFrame1:SetAlpha(alpha)
    ChatBackground:SetScript("OnEnter", function()
        UIFrameFadeIn(ChatBackground, 0.4, ChatBackground:GetAlpha(), 1)
        UIFrameFadeIn(ChatFrame1, 0.4, ChatFrame1:GetAlpha(), 1)
    end)
    ChatBackground:SetScript("OnLeave", function()
        UIFrameFadeOut(ChatBackground, 0.8, ChatBackground:GetAlpha(), 0)
        UIFrameFadeOut(ChatFrame1, 0.8, ChatFrame1:GetAlpha(), alpha)
    end)
end)
```
#### Auto height of chat bar buttons [(Screenshot)](https://user-images.githubusercontent.com/1249672/236501609-c981fb99-e33b-4291-8f6a-eadf2e9a1316.png)
```lua
local frame = CreateFrame("Frame")
frame:RegisterEvent("PLAYER_LOGIN")
frame:SetScript("OnEvent", function()
	local num = C.chat.height > 131 and 7 or 6
	local height = num == 7 and C.chat.height - 20 or C.chat.height - 16
	for i = 1, num do
		local b = _G["ChatBarButton"..i]
		if b then
			local h = height / num
			b:SetHeight(h)
		end
	end
end)
```