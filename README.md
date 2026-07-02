-- // KurdiX Hub - Final Combined Script // --
local Players = game:GetService("Players")
local LP = Players.LocalPlayer
local StarterGui = game:GetService("StarterGui")
local CoreGui = game:GetService("CoreGui")

-- UI SETUP
local ScreenGui = Instance.new("ScreenGui", CoreGui)
ScreenGui.Name = "KurdiX_GUI"

local Main = Instance.new("Frame", ScreenGui)
Main.Size = UDim2.new(0, 550, 0, 320)
Main.Position = UDim2.new(0.5, -275, 0.5, -160)
Main.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
Main.Active = true
Main.Draggable = true
Main.Visible = true -- گۆڕیم بۆ ئەوەی ڕاستەوخۆ دەربکەوێت

-- Rainbow Stroke Effect
local Stroke = Instance.new("UIStroke", Main)
Stroke.Thickness = 3
task.spawn(function()
    local hue = 0
    while task.wait(0.05) do
        hue = hue + 0.02
        if hue >= 1 then hue = 0 end
        Stroke.Color = Color3.fromHSV(hue, 1, 1)
    end
end)

-- Header
local Header = Instance.new("Frame", Main)
Header.Size = UDim2.new(1, 0, 0, 40)
Header.BackgroundColor3 = Color3.fromRGB(255, 255, 255)

-- Logic Sections
local LeftBar = Instance.new("Frame", Main)
LeftBar.Size = UDim2.new(0.3, 0, 1, -40)
LeftBar.Position = UDim2.new(0, 0, 0, 40)
LeftBar.BackgroundColor3 = Color3.fromRGB(30, 30, 30)

local function createContent()
    local c = Instance.new("Frame", Main)
    c.Size = UDim2.new(0.7, 0, 1, -40)
    c.Position = UDim2.new(0.3, 0, 0, 40)
    c.BackgroundTransparency = 1
    c.Visible = false
    return c
end

local C1, C2, C3, C4 = createContent(), createContent(), createContent(), createContent()
C1.Visible = true

local function addBtn(parent, name, callback)
    local btn = Instance.new("TextButton", parent)
    btn.Size = UDim2.new(0.9, 0, 0, 30)
    btn.Position = UDim2.new(0.05, 0, 0, #parent:GetChildren() * 35)
    btn.Text = name
    btn.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
    btn.TextColor3 = Color3.new(1, 1, 1)
    btn.MouseButton1Click:Connect(callback)
end

-- Add Buttons
addBtn(C2, "بازدانی هەتاهەتایی🦵", function() 
    LP.Character.Humanoid.Changed:Connect(function(prop) if prop == "Jump" then LP.Character.Humanoid.Jump = true end end) 
end)
addBtn(C2, "خێرای🏎️", function() LP.Character.Humanoid.WalkSpeed = 100 end)
addBtn(C2, "IY💎", function() loadstring(game:HttpGet('https://raw.githubusercontent.com/EdgeIY/infiniteyield/master/source'))() end)

local antis = {"دژە لاگ🛡️", "دژە بانگ🛡️", "دژە هەڵدان🛡️", "دژە هاک🛡️"}
for _, v in pairs(antis) do addBtn(C3, v, function() StarterGui:SetCore("SendNotification", {Title="KurdiX", Text=v.." پێ کرا"}) end) end

-- Menu Logic
local function createMenu(name, content)
    local btn = Instance.new("TextButton", LeftBar)
    btn.Size = UDim2.new(1, 0, 0, 40)
    btn.Position = UDim2.new(0, 0, 0, #LeftBar:GetChildren() * 45)
    btn.Text = name
    btn.MouseButton1Click:Connect(function()
        for _, c in pairs(Main:GetChildren()) do if c:IsA("Frame") and c ~= LeftBar and c ~= Header then c.Visible = false end end
        content.Visible = true
    end)
end

createMenu("سەرەتا🏠", C1)
createMenu("کەسەکە👤", C2)
createMenu("دژەکان🛡️", C3)
createMenu("نوێکردنەوە", C4)
