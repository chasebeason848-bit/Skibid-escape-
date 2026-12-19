local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer

local POINT_A = Vector3.new(-250, 2249, -32198)
local POINT_B = Vector3.new(-202, 2260, -34323)

local farming = false

-- UI
local gui = Instance.new("ScreenGui")
gui.Name = "Security"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local frame = Instance.new("Frame")
frame.Size = UDim2.fromOffset(240, 120)
frame.Position = UDim2.new(0.5, -120, 0.5, -60)
frame.BackgroundColor3 = Color3.fromRGB(18, 18, 24)
frame.BorderSizePixel = 0
frame.Active = true
frame.Parent = gui
Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 12)

local stroke = Instance.new("UIStroke", frame)
stroke.Color = Color3.fromRGB(0, 170, 255)
stroke.Thickness = 1.5

local gradient = Instance.new("UIGradient", frame)
gradient.Color = ColorSequence.new(
	Color3.fromRGB(28, 28, 40),
	Color3.fromRGB(12, 12, 18)
)
gradient.Rotation = 90

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 36)
title.BackgroundTransparency = 1
title.Text = "Security"
title.Font = Enum.Font.GothamBold
title.TextSize = 20
title.TextColor3 = Color3.fromRGB(0, 170, 255)
title.Parent = frame

local divider = Instance.new("Frame")
divider.Size = UDim2.new(1, -24, 0, 1)
divider.Position = UDim2.fromOffset(12, 38)
divider.BackgroundColor3 = Color3.fromRGB(60, 60, 80)
divider.BorderSizePixel = 0
divider.Parent = frame

local label = Instance.new("TextLabel")
label.Size = UDim2.fromOffset(120, 30)
label.Position = UDim2.fromOffset(16, 62)
label.BackgroundTransparency = 1
label.Text = "Farm Wins"
label.Font = Enum.Font.GothamMedium
label.TextSize = 16
label.TextXAlignment = Enum.TextXAlignment.Left
label.TextColor3 = Color3.fromRGB(235, 235, 245)
label.Parent = frame

local track = Instance.new("TextButton")
track.Size = UDim2.fromOffset(52, 26)
track.Position = UDim2.fromOffset(172, 64)
track.BackgroundColor3 = Color3.fromRGB(50, 50, 65)
track.Text = ""
track.AutoButtonColor = false
track.Parent = frame
Instance.new("UICorner", track).CornerRadius = UDim.new(1, 0)

local knob = Instance.new("Frame")
knob.Size = UDim2.fromOffset(20, 20)
knob.Position = UDim2.fromOffset(3, 3)
knob.BackgroundColor3 = Color3.new(1, 1, 1)
knob.BorderSizePixel = 0
knob.Parent = track
Instance.new("UICorner", knob).CornerRadius = UDim.new(1, 0)

local function setToggleVisual(on)
	local info = TweenInfo.new(0.2, Enum.EasingStyle.Quad)
	TweenService:Create(knob, info, {
		Position = on and UDim2.fromOffset(29, 3) or UDim2.fromOffset(3, 3)
	}):Play()
	TweenService:Create(track, info, {
		BackgroundColor3 = on and Color3.fromRGB(0, 170, 255) or Color3.fromRGB(50, 50, 65)
	}):Play()
end

-- Dragging
do
	local dragging, dragStart, startPos
	frame.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1
			or input.UserInputType == Enum.UserInputType.Touch then
			dragging = true
			dragStart = input.Position
			startPos = frame.Position
			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then
					dragging = false
				end
			end)
		end
	end)
	UserInputService.InputChanged:Connect(function(input)
		if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement
			or input.UserInputType == Enum.UserInputType.Touch) then
			local delta = input.Position - dragStart
			frame.Position = UDim2.new(
				startPos.X.Scale, startPos.X.Offset + delta.X,
				startPos.Y.Scale, startPos.Y.Offset + delta.Y
			)
		end
	end)
end

-- Farm loop
local function getRoot()
	local char = player.Character
	return char and char:FindFirstChild("HumanoidRootPart")
end

local function teleport(pos)
	local root = getRoot()
	if root then
		root.CFrame = CFrame.new(pos)
	end
end

local function farmLoop()
	while farming do
		teleport(POINT_A)
		task.wait(5)
		if not farming then break end
		teleport(POINT_B)
		task.wait(5)
	end
end

track.MouseButton1Click:Connect(function()
	farming = not farming
	setToggleVisual(farming)
	if farming then
		task.spawn(farmLoop)
	end
end)
