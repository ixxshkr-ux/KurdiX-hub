-- // KurdiX Hub - Final Fixed // --
local CoreGui = game:GetService("CoreGui")

-- دڵنیابوون لەوەی ئەگەر پێشتر هەبێت، دەیسڕێتەوە
if CoreGui:FindFirstChild("KurdiX_GUI") then
    CoreGui.KurdiX_GUI:Destroy()
end

-- دروستکردنی پەنجەرە
local ScreenGui = Instance.new("ScreenGui", CoreGui)
ScreenGui.Name = "KurdiX_GUI"

local Main = Instance.new("Frame", ScreenGui)
Main.Size = UDim2.new(0, 300, 0, 200) -- قەبارەی گونجاو بۆ ئایپاد
Main.Position = UDim2.new(0.5, -150, 0.5, -100)
Main.BackgroundColor3 = Color3.fromRGB(40, 40, 40)
Main.Active = true
Main.Draggable = true
Main.Visible = true -- بۆ ئەوەی ڕاستەوخۆ دەربکەوێت

-- ناونیشان
local Title = Instance.new("TextLabel", Main)
Title.Size = UDim2.new(1, 0, 0, 40)
Title.Text = "KurdiX Hub Loaded"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.BackgroundColor3 = Color3.fromRGB(20, 20, 20)

-- دوگمەی تاقیکردنەوە
local TestBtn = Instance.new("TextButton", Main)
TestBtn.Size = UDim2.new(0.8, 0, 0, 50)
TestBtn.Position = UDim2.new(0.1, 0, 0.5, 0)
TestBtn.Text = "Click me!"
TestBtn.BackgroundColor3 = Color3.fromRGB(0, 150, 0)
TestBtn.MouseButton1Click:Connect(function()
    print("KurdiX Hub is working!")
    TestBtn.Text = "Working!"
end)
