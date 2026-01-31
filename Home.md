-- Blox Fruits Player Head Expander (Size 500)

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")

local lp = Players.LocalPlayer
local ENABLED = false
local HEAD_SIZE = 500

-- ===== UI =====
local gui = Instance.new("ScreenGui", lp.PlayerGui)
gui.Name = "PlayerHeadUI"
gui.ResetOnSpawn = false

local frame = Instance.new("Frame", gui)
frame.Size = UDim2.fromScale(0.25, 0.22)
frame.Position = UDim2.fromScale(0.35, 0.35)
frame.BackgroundColor3 = Color3.fromRGB(30,30,30)
frame.BorderSizePixel = 0
frame.Active = true
frame.Draggable = true

local title = Instance.new("TextLabel", frame)
title.Size = UDim2.new(1,0,0.25,0)
title.Text = "Player Head"
title.TextColor3 = Color3.new(1,1,1)
title.BackgroundTransparency = 1
title.TextScaled = true

local toggle = Instance.new("TextButton", frame)
toggle.Position = UDim2.new(0.1,0,0.35,0)
toggle.Size = UDim2.new(0.8,0,0.3,0)
toggle.Text = "OFF"
toggle.BackgroundColor3 = Color3.fromRGB(150,50,50)
toggle.TextColor3 = Color3.new(1,1,1)
toggle.TextScaled = true

toggle.MouseButton1Click:Connect(function()
	ENABLED = not ENABLED
	toggle.Text = ENABLED and "ON" or "OFF"
	toggle.BackgroundColor3 = ENABLED and Color3.fromRGB(50,150,50) or Color3.fromRGB(150,50,50)
end)

-- ===== Head拡大 =====
RunService.RenderStepped:Connect(function()
	if not ENABLED then return end

	for _,plr in pairs(Players:GetPlayers()) do
		if plr ~= lp and plr.Character then
			local head = plr.Character:FindFirstChild("Head")
			if head and head:IsA("BasePart") then
				pcall(function()
					head.Size = Vector3.new(HEAD_SIZE, HEAD_SIZE, HEAD_SIZE)
					head.CanCollide = false
					head.Massless = true
				end)
			end
		end
	end
end)