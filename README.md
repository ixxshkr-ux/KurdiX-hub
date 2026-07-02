-- KurdiX Hub Fixed Loader
local HttpService = game:GetService("HttpService")
local url = "https://raw.githubusercontent.com/4hzwhyvrkt-star/KurdiX-Hub/refs/heads/main/KurdiX.lua"

local success, result = pcall(function()
    return game:HttpGet(url)
end)

if success then
    loadstring(result)()
else
    warn("KurdiX Hub Failed: " .. tostring(result))
end
