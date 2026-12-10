-- 🔒 MENG HUB USERNAME LOCK
local Players = game:GetService("Players")
local LP = Players.LocalPlayer

local AllowedUsers = {
["Name"] = true,
}

if not LP or not AllowedUsers[LP.Name] then
if LP then
LP:Kick("MENG HUB - Wrong Username!")
end
return
end

-- Username Verified
