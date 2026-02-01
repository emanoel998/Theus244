-- =====================================================
-- AIMBOT + ESP | PC & MOBILE | RAYFIELD
-- Executor: EB / Tevez
-- =====================================================

local Rayfield = loadstring(game:HttpGet("https://sirius.menu/rayfield"))()

-- SERVIÇOS
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local Camera = workspace.CurrentCamera

local LP = Players.LocalPlayer
local Mouse = LP:GetMouse()

-- ================= DETECTA MOBILE =================
local IsMobile = UIS.TouchEnabled and not UIS.MouseEnabled

-- ================= CONFIG =================
local Aimbot = false
local StrongAim = false
local TeamCheck = true
local AimPart = "Head"

local FOVRadius = 1000
local FOVEnabled = true

local ESP_Box, ESP_Line, ESP_Name = false, false, false
local AutoFarm = false
local AntiLag = false

-- ================= WINDOW =================
local Window = Rayfield:CreateWindow({
    Name = "Aimbot + ESP | Tevez",
    LoadingTitle = "Carregando",
    LoadingSubtitle = "PC & Mobile",
    ConfigurationSaving = { Enabled = false }
})

local CombatTab = Window:CreateTab("Aimbot 🎯", 4483362458)
local ESPTab = Window:CreateTab("ESP 👁️", 4483362458)
local ExtraTab = Window:CreateTab("Extras ⚙️", 4483362458)

-- ================= FOV (CENTRO DA TELA) =================
local FOV = Drawing.new("Circle")
FOV.Color = Color3.fromRGB(0,255,0)
FOV.Thickness = 1
FOV.NumSides = 100
FOV.Filled = false

RunService.RenderStepped:Connect(function()
    FOV.Position = Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y/2)
    FOV.Radius = FOVRadius
    FOV.Visible = FOVEnabled
end)

-- ================= FUNÇÕES =================
local function Enemy(plr)
    if not TeamCheck then return true end
    return plr.Team ~= LP.Team
end

local function GetTarget()
    local closest, dist = nil, FOVRadius

    for _,p in pairs(Players:GetPlayers()) do
        if p ~= LP and p.Character and p.Character:FindFirstChild(AimPart) and Enemy(p) then
            local pos, onscreen = Camera:WorldToViewportPoint(p.Character[AimPart].Position)
            if onscreen then
                local center = Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y/2)
                local d = (Vector2.new(pos.X,pos.Y) - center).Magnitude
                if d < dist then
                    dist = d
                    closest = p
                end
            end
        end
    end
    return closest
end

-- ================= AIMBOT =================
RunService.RenderStepped:Connect(function()
    if not Aimbot then return end

    if not IsMobile and not UIS:IsMouseButtonPressed(Enum.UserInputType.MouseButton2) then
        return
    end

    local target = GetTarget()
    if target and target.Character then
        local part = target.Character[AimPart]
        local smooth = StrongAim and 1 or 0.15

        Camera.CFrame = Camera.CFrame:Lerp(
            CFrame.new(Camera.CFrame.Position, part.Position),
            smooth
        )
    end
end)

-- ================= AUTO FARM =================
RunService.RenderStepped:Connect(function()
    if AutoFarm then
        local t = GetTarget()
        if t and t.Character and t.Character:FindFirstChild("HumanoidRootPart") then
            LP.Character.HumanoidRootPart.CFrame =
                t.Character.HumanoidRootPart.CFrame * CFrame.new(0,0,3)
        end
    end
end)

-- ================= ESP =================
local ESPs = {}

local function CreateESP(p)
    if p == LP then return end

    local box = Drawing.new("Square")
    box.Thickness = 1
    box.Filled = false
    box.Color = Color3.fromRGB(255,0,0)

    local line = Drawing.new("Line")
    line.Thickness = 1
    line.Color = Color3.fromRGB(255,255,255)

    local name = Drawing.new("Text")
    name.Size = 14
    name.Center = true
    name.Outline = true
    name.Color = Color3.fromRGB(255,255,255)

    ESPs[p] = {box,line,name}

    RunService.RenderStepped:Connect(function()
        if p.Character and p.Character:FindFirstChild("HumanoidRootPart") and Enemy(p) then
            local hrp = p.Character.HumanoidRootPart
            local pos, on = Camera:WorldToViewportPoint(hrp.Position)

            if on then
                box.Size = Vector2.new(30,45)
                box.Position = Vector2.new(pos.X-15,pos.Y-22)
                box.Visible = ESP_Box

                line.From = Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y)
                line.To = Vector2.new(pos.X,pos.Y)
                line.Visible = ESP_Line

                name.Text = p.Name
                name.Position = Vector2.new(pos.X,pos.Y-30)
                name.Visible = ESP_Name
            else
                box.Visible, line.Visible, name.Visible = false,false,false
            end
        else
            box.Visible, line.Visible, name.Visible = false,false,false
        end
    end)
end

for _,p in pairs(Players:GetPlayers()) do CreateESP(p) end
Players.PlayerAdded:Connect(CreateESP)

-- ================= ANTI LAG =================
ExtraTab:CreateToggle({
    Name = "Anti Lag",
    Callback = function(v)
        AntiLag = v
        if v then
            for _,d in pairs(workspace:GetDescendants()) do
                if d:IsA("BasePart") then
                    d.Material = Enum.Material.SmoothPlastic
                    d.Reflectance = 0
                end
            end
        end
    end
})

-- ================= GUI =================
CombatTab:CreateToggle({Name="Aimbot", Callback=function(v) Aimbot=v end})
CombatTab:CreateToggle({Name="Modo Forte", Callback=function(v) StrongAim=v end})
CombatTab:CreateToggle({Name="Team Check", Callback=function(v) TeamCheck=v end})

CombatTab:CreateDropdown({
    Name="Parte do Corpo",
    Options={"Head","HumanoidRootPart"},
    Callback=function(v) AimPart=v end
})

CombatTab:CreateSlider({
    Name="FOV",
    Range={100,1500},
    CurrentValue=1000,
    Callback=function(v) FOVRadius=v end
})

ESPTab:CreateToggle({Name="ESP Caixa", Callback=function(v) ESP_Box=v end})
ESPTab:CreateToggle({Name="ESP Linha", Callback=function(v) ESP_Line=v end})
ESPTab:CreateToggle({Name="ESP Nome", Callback=function(v) ESP_Name=v end})

ExtraTab:CreateToggle({Name="Auto Farm", Callback=function(v) AutoFarm=v end})

Rayfield:Notify({
    Title="Carregado!",
    Content="Aimbot PC/Mobile + ESP + Auto Farm",
    Duration=6
})
