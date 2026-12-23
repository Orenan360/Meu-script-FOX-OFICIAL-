local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")
local LocalPlayer = Players.LocalPlayer

local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/xHeptc/Kavo-UI-Library/main/source.lua"))()
local Window = Library.CreateLib("MOD Hub", "DarkTheme")

pcall(function()
	Library:ToggleUI()
end)

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "ModCircleGui"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling

local okCore = pcall(function()
	ScreenGui.Parent = game:GetService("CoreGui")
end)
if not okCore then
	ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")
end

local ModButton = Instance.new("TextButton")
ModButton.Name = "ModButton"
ModButton.Size = UDim2.new(0, 62, 0, 62)
ModButton.Position = UDim2.new(0, 20, 0.5, -31)
ModButton.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
ModButton.Text = "MOD"
ModButton.TextColor3 = Color3.fromRGB(255, 255, 255)
ModButton.Font = Enum.Font.GothamBlack
ModButton.TextSize = 15
ModButton.AutoButtonColor = false
ModButton.Active = true
ModButton.Parent = ScreenGui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(1, 0)
corner.Parent = ModButton

local stroke = Instance.new("UIStroke")
stroke.Color = Color3.fromRGB(168, 85, 247)
stroke.Thickness = 2.5
stroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
stroke.Parent = ModButton

local dragging = false
local moved = false
local dragInput = nil
local dragStart = Vector2.zero
local startPos = UDim2.zero

ModButton.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseButton1 then
		dragging = true
		moved = false
		dragStart = input.Position
		startPos = ModButton.Position
		input.Changed:Connect(function()
			if input.UserInputState == Enum.UserInputState.End then
				dragging = false
			end
		end)
	end
end)

ModButton.InputChanged:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.Touch or input.UserInputType == Enum.UserInputType.MouseMovement then
		dragInput = input
	end
end)

UserInputService.InputChanged:Connect(function(input)
	if dragging and input == dragInput then
		local delta = input.Position - dragStart
		if delta.Magnitude > 8 then
			moved = true
		end
		ModButton.Position = UDim2.new(
			startPos.X.Scale,
			startPos.X.Offset + delta.X,
			startPos.Y.Scale,
			startPos.Y.Offset + delta.Y
		)
	end
end)

ModButton.MouseButton1Click:Connect(function()
	if moved then return end
	pcall(function()
		Library:ToggleUI()
	end)
end)

local EspTab = Window:NewTab("ESP")
local EspPlayerSec = EspTab:NewSection("ESP Player")
local EspCarSec = EspTab:NewSection("ESP Carro")
local EspHpSec = EspTab:NewSection("ESP Vida")

local ESP_State = {
	Player = false,
	Car = false,
	Health = false,
}

local Cache = {
	Player = {},
	Car = {},
	Health = {},
}

local function clearCache(tbl)
	for k, v in pairs(tbl) do
		pcall(function()
			if v then v:Destroy() end
		end)
		tbl[k] = nil
	end
end

local function makeTag(parent, text, color, offsetY)
	local bb = Instance.new("BillboardGui")
	bb.Adornee = parent
	bb.Size = UDim2.new(0, 140, 0, 26)
	bb.StudsOffset = Vector3.new(0, offsetY or 3.2, 0)
	bb.AlwaysOnTop = true

	local lbl = Instance.new("TextLabel")
	lbl.Size = UDim2.new(1, 0, 1, 0)
	lbl.BackgroundTransparency = 1
	lbl.Text = text
	lbl.TextColor3 = color
	lbl.TextStrokeTransparency = 0.25
	lbl.Font = Enum.Font.GothamBold
	lbl.TextSize = 12
	lbl.Parent = bb

	bb.Parent = parent
	return bb
end

local function makeHealthBar(parent, offsetY)
	local bb = Instance.new("BillboardGui")
	bb.Name = "HpBarESP"
	bb.Adornee = parent
	bb.Size = UDim2.new(0, 70, 0, 7)
	bb.StudsOffset = Vector3.new(0, offsetY or 4.4, 0)
	bb.AlwaysOnTop = true

	local bg = Instance.new("Frame")
	bg.Name = "Bg"
	bg.Size = UDim2.new(1, 0, 1, 0)
	bg.BackgroundColor3 = Color3.fromRGB(15, 15, 20)
	bg.BackgroundTransparency = 0.2
	bg.BorderSizePixel = 0
	bg.Parent = bb

	local bgCorner = Instance.new("UICorner")
	bgCorner.CornerRadius = UDim.new(0, 4)
	bgCorner.Parent = bg

	local bgStroke = Instance.new("UIStroke")
	bgStroke.Color = Color3.fromRGB(0, 0, 0)
	bgStroke.Thickness = 1
	bgStroke.Parent = bg

	local fill = Instance.new("Frame")
	fill.Name = "Fill"
	fill.Size = UDim2.new(1, 0, 1, 0)
	fill.BackgroundColor3 = Color3.fromRGB(70, 255, 125)
	fill.BorderSizePixel = 0
	fill.Parent = bg

	local fillCorner = Instance.new("UICorner")
	fillCorner.CornerRadius = UDim.new(0, 4)
	fillCorner.Parent = fill

	bb.Parent = parent
	return bb
end

EspPlayerSec:NewToggle("ESP Player", "Mostra nome e distância", function(state)
	ESP_State.Player = state
	if not state then clearCache(Cache.Player) end
end)

EspCarSec:NewToggle("ESP Carro", "Mostra veículos no mapa", function(state)
	ESP_State.Car = state
	if not state then clearCache(Cache.Car) end
end)

EspHpSec:NewToggle("ESP Vida", "Barra de vida visual leve", function(state)
	ESP_State.Health = state
	if not state then clearCache(Cache.Health) end
end)

RunService.RenderStepped:Connect(function()
	local myHRP = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")

	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer and plr.Character then
			local hrp = plr.Character:FindFirstChild("HumanoidRootPart")
			local hum = plr.Character:FindFirstChildOfClass("Humanoid")
			local dist = (myHRP and hrp) and math.floor((myHRP.Position - hrp.Position).Magnitude) or 0

			if ESP_State.Player and hrp then
				local tag = Cache.Player[plr]
				if not tag or not tag.Parent then
					tag = makeTag(hrp, "", Color3.fromRGB(0, 225, 255), 3.2)
					Cache.Player[plr] = tag
				end
				tag.TextLabel.Text = string.format("%s [%dm]", plr.DisplayName, dist)
			elseif Cache.Player[plr] then
				Cache.Player[plr]:Destroy()
				Cache.Player[plr] = nil
			end

			if ESP_State.Health and hrp and hum then
				local bar = Cache.Health[plr]
				if not bar or not bar.Parent then
					bar = makeHealthBar(hrp, 4.4)
					Cache.Health[plr] = bar
				end
				local fill = bar.Bg.Fill
				local ratio = math.clamp(hum.Health / math.max(1, hum.MaxHealth), 0, 1)
				fill.Size = UDim2.new(ratio, 0, 1, 0)
				if ratio >= 0.5 then
					fill.BackgroundColor3 = Color3.fromRGB(255, 205, 55):Lerp(Color3.fromRGB(70, 255, 125), (ratio - 0.5) * 2)
				else
					fill.BackgroundColor3 = Color3.fromRGB(255, 65, 85):Lerp(Color3.fromRGB(255, 205, 55), ratio * 2)
				end
			elseif Cache.Health[plr] then
				Cache.Health[plr]:Destroy()
				Cache.Health[plr] = nil
			end
		end
	end

	if ESP_State.Car then
		for _, obj in ipairs(Workspace:GetDescendants()) do
			if obj:IsA("VehicleSeat") and obj.Parent then
				local model = obj.Parent
				local dist = myHRP and math.floor((myHRP.Position - obj.Position).Magnitude) or 0
				local tag = Cache.Car[model]
				if not tag or not tag.Parent then
					tag = makeTag(obj, string.format("Carro [%dm]", dist), Color3.fromRGB(255, 200, 0), 2.5)
					Cache.Car[model] = tag
				else
					tag.TextLabel.Text = string.format("Carro [%dm]", dist)
				end
			end
		end
	end
end)

local function getOtherNames()
	local list = {}
	for _, plr in ipairs(Players:GetPlayers()) do
		if plr ~= LocalPlayer then
			table.insert(list, plr.Name)
		end
	end
	return list
end

local function getMyHRP()
	return LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
end

local function getTargetHRP(name)
	local p = name and Players:FindFirstChild(name)
	return p and p.Character and p.Character:FindFirstChild("HumanoidRootPart")
end

local TrollTab = Window:NewTab("Troll")
local TrollSec = TrollTab:NewSection("Troll")

local SelectedTarget = nil
local OrbitConn = nil
local AttachConn = nil
local OrbitAngle = 0
local SpinOn = false
local SpectateOn = false

local TrollDropdown = TrollSec:NewDropdown("Alvo", "Escolha um jogador", getOtherNames(), function(opt)
	SelectedTarget = opt
end)

TrollSec:NewButton("Atualizar Alvos", "Recarrega jogadores", function()
	TrollDropdown:Refresh(getOtherNames())
end)

TrollSec:NewToggle("Orbitar Alvo", "Gira ao redor do alvo", function(state)
	if OrbitConn then OrbitConn:Disconnect(); OrbitConn = nil end
	if state then
		OrbitConn = RunService.Heartbeat:Connect(function(dt)
			local myHRP = getMyHRP()
			local tHRP = getTargetHRP(SelectedTarget)
			if myHRP and tHRP then
				OrbitAngle += dt * 7
				local offset = Vector3.new(math.cos(OrbitAngle) * 5, 1.5, math.sin(OrbitAngle) * 5)
				myHRP.CFrame = CFrame.lookAt(tHRP.Position + offset, tHRP.Position)
			end
		end)
	end
end)

TrollSec:NewToggle("Grudar nas Costas", "Cola atrás do alvo", function(state)
	if AttachConn then AttachConn:Disconnect(); AttachConn = nil end
	if state then
		AttachConn = RunService.Heartbeat:Connect(function()
			local myHRP = getMyHRP()
			local tHRP = getTargetHRP(SelectedTarget)
			if myHRP and tHRP then
				myHRP.CFrame = tHRP.CFrame * CFrame.new(0, 0, 2.2)
			end
		end)
	end
end)

TrollSec:NewButton("Empurrão", "Fling leve no alvo", function()
	local myHRP = getMyHRP()
	local tHRP = getTargetHRP(SelectedTarget)
	if not myHRP or not tHRP then return end
	local oldPos = myHRP.CFrame
	local bav = Instance.new("BodyAngularVelocity")
	bav.AngularVelocity = Vector3.new(0, 9999, 0)
	bav.MaxTorque = Vector3.new(math.huge, math.huge, math.huge)
	bav.P = 1250
	bav.Parent = myHRP
	local t0 = os.clock()
	while os.clock() - t0 < 0.45 do
		tHRP = getTargetHRP(SelectedTarget)
		if not tHRP then break end
		myHRP.CFrame = tHRP.CFrame * CFrame.new(0, 0, -1)
		RunService.Heartbeat:Wait()
	end
	bav:Destroy()
	myHRP.AssemblyLinearVelocity = Vector3.zero
	myHRP.AssemblyAngularVelocity = Vector3.zero
	myHRP.CFrame = oldPos
end)

TrollSec:NewToggle("Focar Câmera no Alvo", "Observa o alvo", function(state)
	SpectateOn = state
	local cam = Workspace.CurrentCamera
	if not state then
		local hum = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
		if hum then cam.CameraSubject = hum end
		return
	end
	task.spawn(function()
		while SpectateOn do
			local p = SelectedTarget and Players:FindFirstChild(SelectedTarget)
			local hum = p and p.Character and p.Character:FindFirstChildOfClass("Humanoid")
			if hum then cam.CameraSubject = hum end
			task.wait(0.2)
		end
	end)
end)

TrollSec:NewToggle("Modo Pião", "Gira seu personagem", function(state)
	SpinOn = state
end)

RunService.Heartbeat:Connect(function(dt)
	if SpinOn then
		local hrp = getMyHRP()
		if hrp then
			hrp.CFrame = hrp.CFrame * CFrame.Angles(0, dt * 18, 0)
		end
	end
end)
