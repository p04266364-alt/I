# local Players = game:GetService("Players")
local player = Players.LocalPlayer

local gui = Instance.new("ScreenGui")
gui.Name = "PhoenixSpeed"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 260, 0, 190)
frame.Position = UDim2.new(0.5, -130, 0.5, -95)
frame.BackgroundColor3 = Color3.fromRGB(20, 20, 27)
frame.Parent = gui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 12)
corner.Parent = frame

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 40)
title.BackgroundTransparency = 1
title.Text = "PHOENIX SPEED"
title.TextColor3 = Color3.fromRGB(80, 255, 160)
title.TextSize = 20
title.Parent = frame

local input = Instance.new("TextBox")
input.Size = UDim2.new(0.8, 0, 0, 40)
input.Position = UDim2.new(0.1, 0, 0, 55)
input.PlaceholderText = "Speed (16-1000)"
input.Text = ""
input.Parent = frame

local execute = Instance.new("TextButton")
execute.Size = UDim2.new(0.8, 0, 0, 40)
execute.Position = UDim2.new(0.1, 0, 0, 110)
execute.Text = "EXECUTE"
execute.BackgroundColor3 = Color3.fromRGB(20, 150, 90)
execute.TextColor3 = Color3.new(1, 1, 1)
execute.Parent = frame

execute.MouseButton1Click:Connect(function()
    local speed = tonumber(input.Text)

    if speed and speed >= 16 and speed <= 1000 then
        local character = player.Character
        local humanoid = character and character:FindFirstChildOfClass("Humanoid")

        if humanoid then
            humanoid.WalkSpeed = speed
        end
    else
        input.Text = "Enter 16-1000"
    end
end)
