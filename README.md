--[[
    APE VANGUARD HUB V7.1 ULTIMATE
    CORRECTED EDITION
    PC + MOBILE
]]

repeat task.wait() until game:IsLoaded()

--==================================================
-- SERVICES
--==================================================

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local UIS = game:GetService("UserInputService")
local VirtualUser = game:GetService("VirtualUser")
local HttpService = game:GetService("HttpService")
local Workspace = game:GetService("Workspace")

local Player = Players.LocalPlayer
local Env = (getgenv and getgenv()) or _G

--==================================================
-- CLEAN PREVIOUS VERSION
--==================================================

if Env.APE_VANGUARD_CLEANUP then
    pcall(Env.APE_VANGUARD_CLEANUP)
end

local Running = true
local Connections = {}
local Highlights = {}
local OriginalCollision = {}
local OriginalGraphics = {}

--==================================================
-- DEFAULT CONFIG
--==================================================

local Defaults = {
    ESP = false,
    Fullbright = false,
    ForceFOV = false,
    FOV = 100,

    Speed = false,
    SpeedValue = 60,

    Jump = false,
    JumpValue = 100,

    AirSpeed = false,
    AirSpeedValue = 60,
    AirControl = false,

    Noclip = false,

    WallClimb = false,
    ClimbSpeed = 35,

    DashSpeed = 100,
    DashCooldown = 0.7,

    AntiAFK = true,

    FPSBoost = false,
    RemoveTextures = false,
    RemoveDecals = false,
    DisableShadows = false,
    DisableParticles = false,
    DisableFog = false,

    FPSCounter = false
}

local Config = table.clone(Defaults)

--==================================================
-- FLUENT
--==================================================

local success, Fluent = pcall(function()
    return loadstring(game:HttpGet(
        "https://github.com/dawid-scripts/Fluent/releases/latest/download/main.lua"
    ))()
end)

if not success or not Fluent then
    warn("[APE VANGUARD] Não foi possível carregar a interface.")
    return
end

local Window = Fluent:CreateWindow({
    Title = "APE VANGUARD HUB",
    SubTitle = "V7.1 CORRECTED",
    TabWidth = 160,
    Size = UDim2.fromOffset(580, 480),
    Acrylic = false,
    Theme = "Dark",
    MinimizeKey = Enum.KeyCode.RightControl
})

local Tabs = {
    Visual = Window:AddTab({Title = "Visual & ESP", Icon = "eye"}),
    Player = Window:AddTab({Title = "Player", Icon = "user"}),
    Movement = Window:AddTab({Title = "Movement", Icon = "zap"}),
    Survival = Window:AddTab({Title = "Sobrevivência", Icon = "shield"}),
    Performance = Window:AddTab({Title = "Performance", Icon = "gauge"}),
    Configurations = Window:AddTab({Title = "Configurações", Icon = "settings"})
}

local function Notify(title, content, duration)
    pcall(function()
        Fluent:Notify({
            Title = title,
            Content = content,
            Duration = duration or 4
        })
    end)
end

--==================================================
-- CHARACTER
--==================================================

local Character
local Humanoid
local RootPart

local OriginalMovement = {}
local SpeedApplied = false
local JumpApplied = false

local function GetCharacter()
    Character = Player.Character

    if not Character then
        return false
    end

    Humanoid = Character:FindFirstChildOfClass("Humanoid")
    RootPart = Character:FindFirstChild("HumanoidRootPart")

    return Humanoid ~= nil and RootPart ~= nil
end

local function SaveMovement()
    if not GetCharacter() then
        return
    end

    OriginalMovement = {
        WalkSpeed = Humanoid.WalkSpeed,
        JumpPower = Humanoid.JumpPower,
        JumpHeight = Humanoid.JumpHeight,
        UseJumpPower = Humanoid.UseJumpPower
    }

    SpeedApplied = false
    JumpApplied = false
end

local function RestoreSpeed()
    if Humanoid and Humanoid.Parent and SpeedApplied then
        Humanoid.WalkSpeed = OriginalMovement.WalkSpeed or 16
    end

    SpeedApplied = false
end

local function RestoreJump()
    if Humanoid and Humanoid.Parent and JumpApplied then
        Humanoid.UseJumpPower = OriginalMovement.UseJumpPower

        if OriginalMovement.UseJumpPower then
            Humanoid.JumpPower = OriginalMovement.JumpPower
        else
            Humanoid.JumpHeight = OriginalMovement.JumpHeight
        end
    end

    JumpApplied = false
end

local function RestoreMovement()
    RestoreSpeed()
    RestoreJump()
end

local function CharacterAdded(char)
    Character = char
    task.wait(1)

    if not Running then
        return
    end

    GetCharacter()
    SaveMovement()

    table.clear(OriginalCollision)

    if Config.Noclip then
        task.defer(function()
            if Running then
                GetCharacter()
            end
        end)
    end
end

table.insert(Connections, Player.CharacterAdded:Connect(CharacterAdded))

if Player.Character then
    CharacterAdded(Player.Character)
end

--==================================================
-- ESP
--==================================================

local function RemoveESP()
    for model, highlight in pairs(Highlights) do
        pcall(function()
            highlight:Destroy()
        end)

        Highlights[model] = nil
    end
end

local function IsPlayerCharacter(model)
    for _, otherPlayer in ipairs(Players:GetPlayers()) do
        if otherPlayer.Character == model then
            return true
        end
    end

    return false
end

local function AddESP(model)
    if not Config.ESP then
        return
    end

    if not model:IsA("Model") then
        return
    end

    if model == Character or IsPlayerCharacter(model) then
        return
    end

    if not model:FindFirstChildOfClass("Humanoid") then
        return
    end

    if Highlights[model] then
        return
    end

    local highlight = Instance.new("Highlight")
    highlight.Name = "APE_ESP"
    highlight.Adornee = model
    highlight.FillColor = Color3.fromRGB(255, 55, 55)
    highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
    highlight.FillTransparency = 0.65
    highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
    highlight.Parent = model

    Highlights[model] = highlight
end

local function UpdateESP()
    if not Config.ESP then
        RemoveESP()
        return
    end

    for _, object in ipairs(Workspace:GetDescendants()) do
        if object:IsA("Model") then
            AddESP(object)
        end
    end
end

task.spawn(function()
    while Running do
        if Config.ESP then
            pcall(UpdateESP)
        end

        task.wait(2)
    end
end)

--==================================================
-- LIGHTING
--==================================================

local OriginalLighting = {
    Ambient = Lighting.Ambient,
    OutdoorAmbient = Lighting.OutdoorAmbient,
    Brightness = Lighting.Brightness,
    GlobalShadows = Lighting.GlobalShadows,
    FogEnd = Lighting.FogEnd
}

local function ApplyLighting()
    if Config.Fullbright then
        Lighting.Ambient = Color3.new(1, 1, 1)
        Lighting.OutdoorAmbient = Color3.new(1, 1, 1)
        Lighting.Brightness = 3
    else
        Lighting.Ambient = OriginalLighting.Ambient
        Lighting.OutdoorAmbient = OriginalLighting.OutdoorAmbient
        Lighting.Brightness = OriginalLighting.Brightness
    end

    Lighting.GlobalShadows =
        (Config.Fullbright or Config.DisableShadows)
        and false
        or OriginalLighting.GlobalShadows

    Lighting.FogEnd =
        (Config.Fullbright or Config.DisableFog)
        and 100000
        or OriginalLighting.FogEnd
end

--==================================================
-- NOCLIP - CORRECTED
--==================================================

local function RestoreNoclip()
    for part, originalValue in pairs(OriginalCollision) do
        if part and part.Parent then
            pcall(function()
                part.CanCollide = originalValue
            end)
        end
    end

    table.clear(OriginalCollision)
end

local function SetNoclip(value)
    Config.Noclip = value

    if not value then
        RestoreNoclip()
    end
end

local function UpdateNoclip()
    if not Config.Noclip or not GetCharacter() then
        return
    end

    for _, part in ipairs(Character:GetDescendants()) do
        if part:IsA("BasePart") then
            if OriginalCollision[part] == nil then
                OriginalCollision[part] = part.CanCollide
            end

            part.CanCollide = false
        end
    end
end

--==================================================
-- DASH - CORRECTED
--==================================================

local LastDash = 0

local function Dash()
    if not GetCharacter() then
        return
    end

    local now = os.clock()

    if now - LastDash < Config.DashCooldown then
        return
    end

    LastDash = now

    local camera = Workspace.CurrentCamera

    if not camera then
        return
    end

    local direction = camera.CFrame.LookVector
    local horizontal = Vector3.new(direction.X, 0, direction.Z)

    if horizontal.Magnitude < 0.01 then
        return
    end

    horizontal = horizontal.Unit

    local current = RootPart.AssemblyLinearVelocity

    RootPart.AssemblyLinearVelocity = Vector3.new(
        horizontal.X * Config.DashSpeed,
        current.Y,
        horizontal.Z * Config.DashSpeed
    )
end

--==================================================
-- WALL CLIMB - CORRECTED
--==================================================

local function WallClimb()
    if not Config.WallClimb or not GetCharacter() then
        return
    end

    -- Só escala enquanto o jogador segura pulo.
    if not UIS:IsKeyDown(Enum.KeyCode.Space) then
        return
    end

    -- Exige movimento em direção à parede.
    local moveDirection = Humanoid.MoveDirection

    if moveDirection.Magnitude < 0.1 then
        return
    end

    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.FilterDescendantsInstances = {Character}

    local result = Workspace:Raycast(
        RootPart.Position,
        moveDirection.Unit * 3,
        params
    )

    if not result then
        return
    end

    -- Só sobe se encontrar uma superfície aproximadamente vertical.
    if math.abs(result.Normal.Y) > 0.35 then
        return
    end

    local velocity = RootPart.AssemblyLinearVelocity

    RootPart.AssemblyLinearVelocity = Vector3.new(
        velocity.X,
        Config.ClimbSpeed,
        velocity.Z
    )
end

--==================================================
-- MOVEMENT - CORRECTED
--==================================================

local function UpdateMovement()
    if not GetCharacter() then
        return
    end

    -- SPEED INDEPENDENTE DE PAREDES
    if Config.Speed then
        if not SpeedApplied then
            OriginalMovement.WalkSpeed = Humanoid.WalkSpeed
            SpeedApplied = true
        end

        Humanoid.WalkSpeed = Config.SpeedValue
    else
        RestoreSpeed()
    end

    -- JUMP INDEPENDENTE DO SPEED
    if Config.Jump then
        if not JumpApplied then
            OriginalMovement.UseJumpPower = Humanoid.UseJumpPower
            OriginalMovement.JumpPower = Humanoid.JumpPower
            OriginalMovement.JumpHeight = Humanoid.JumpHeight
            JumpApplied = true
        end

        Humanoid.UseJumpPower = true
        Humanoid.JumpPower = Config.JumpValue
    else
        RestoreJump()
    end

    -- AIR SPEED: SÓ ALTERA NO AR
    if Config.AirSpeed and Humanoid.FloorMaterial == Enum.Material.Air then
        local direction = Humanoid.MoveDirection

        if direction.Magnitude > 0.05 then
            local velocity = RootPart.AssemblyLinearVelocity

            RootPart.AssemblyLinearVelocity = Vector3.new(
                direction.X * Config.AirSpeedValue,
                velocity.Y,
                direction.Z * Config.AirSpeedValue
            )
        end
    end

    UpdateNoclip()
    WallClimb()
end

table.insert(Connections, RunService.Heartbeat:Connect(function()
    if Running then
        UpdateMovement()
    end
end))

--==================================================
-- FOV
--==================================================

local OriginalFOV = Workspace.CurrentCamera
    and Workspace.CurrentCamera.FieldOfView
    or 70

table.insert(Connections, RunService.RenderStepped:Connect(function()
    if not Running then
        return
    end

    local camera = Workspace.CurrentCamera

    if camera and Config.ForceFOV then
        camera.FieldOfView = Config.FOV
    end
end))

--==================================================
-- GRAPHICS
--==================================================

local function RestoreGraphics()
    for object, properties in pairs(OriginalGraphics) do
        if object and object.Parent then
            for property, value in pairs(properties) do
                pcall(function()
                    object[property] = value
                end)
            end
        end
    end

    table.clear(OriginalGraphics)
end

local function SaveProperty(object, property)
    OriginalGraphics[object] = OriginalGraphics[object] or {}

    if OriginalGraphics[object][property] == nil then
        local ok, value = pcall(function()
            return object[property]
        end)

        if ok then
            OriginalGraphics[object][property] = value
        end
    end
end

local function ApplyGraphics()
    RestoreGraphics()

    for _, object in ipairs(Workspace:GetDescendants()) do
        if Config.FPSBoost and object:IsA("BasePart") then
            SaveProperty(object, "Material")
            SaveProperty(object, "Reflectance")

            object.Material = Enum.Material.SmoothPlastic
            object.Reflectance = 0
        end

        if (Config.RemoveTextures or Config.RemoveDecals)
            and (object:IsA("Texture") or object:IsA("Decal")) then

            SaveProperty(object, "Transparency")
            object.Transparency = 1
        end

        if Config.DisableParticles then
            if object:IsA("ParticleEmitter")
                or object:IsA("Trail")
                or object:IsA("Smoke")
                or object:IsA("Fire")
                or object:IsA("Sparkles") then

                SaveProperty(object, "Enabled")
                object.Enabled = false
            end
        end
    end

    ApplyLighting()
end

--==================================================
-- FPS COUNTER
--==================================================

local FPSGui
local FPSLabel
local FrameCount = 0
local LastFPSUpdate = os.clock()

local function CreateFPSCounter()
    if FPSGui then
        FPSGui:Destroy()
        FPSGui = nil
    end

    if not Config.FPSCounter then
        return
    end

    FPSGui = Instance.new("ScreenGui")
    FPSGui.Name = "APE_FPS_COUNTER"
    FPSGui.ResetOnSpawn = false
    FPSGui.Parent = Player:WaitForChild("PlayerGui")

    FPSLabel = Instance.new("TextLabel")
    FPSLabel.Size = UDim2.fromOffset(130, 35)
    FPSLabel.Position = UDim2.fromOffset(15, 15)
    FPSLabel.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
    FPSLabel.TextColor3 = Color3.fromRGB(100, 255, 140)
    FPSLabel.Text = "FPS: --"
    FPSLabel.TextSize = 16
    FPSLabel.Font = Enum.Font.GothamBold
    FPSLabel.Parent = FPSGui

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 8)
    corner.Parent = FPSLabel
end

table.insert(Connections, RunService.RenderStepped:Connect(function()
    if not Running or not Config.FPSCounter then
        return
    end

    FrameCount += 1

    if os.clock() - LastFPSUpdate >= 1 then
        if FPSLabel then
            FPSLabel.Text = "FPS: " .. FrameCount
        end

        FrameCount = 0
        LastFPSUpdate = os.clock()
    end
end))

--==================================================
-- MOBILE DASH
--==================================================

local DashGui

local function CreateDashButton()
    if not UIS.TouchEnabled then
        return
    end

    local playerGui = Player:WaitForChild("PlayerGui")

    local old = playerGui:FindFirstChild("APE_DASH_GUI")

    if old then
        old:Destroy()
    end

    DashGui = Instance.new("ScreenGui")
    DashGui.Name = "APE_DASH_GUI"
    DashGui.ResetOnSpawn = false
    DashGui.Parent = playerGui

    local button = Instance.new("TextButton")
    button.Name = "DashButton"
    button.Size = UDim2.fromOffset(75, 75)
    button.Position = UDim2.new(1, -110, 1, -190)
    button.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
    button.Text = "DASH"
    button.TextColor3 = Color3.new(1, 1, 1)
    button.TextSize = 18
    button.Font = Enum.Font.GothamBold
    button.Parent = DashGui

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(1, 0)
    corner.Parent = button

    local stroke = Instance.new("UIStroke")
    stroke.Color = Color3.fromRGB(130, 90, 255)
    stroke.Thickness = 2
    stroke.Parent = button

    button.Activated:Connect(Dash)
end

CreateDashButton()

--==================================================
-- INPUT
--==================================================

table.insert(Connections, UIS.InputBegan:Connect(function(input, processed)
    if processed or not Running then
        return
    end

    if input.KeyCode == Enum.KeyCode.Q then
        Dash()
    elseif input.KeyCode == Enum.KeyCode.N then
        SetNoclip(not Config.Noclip)
    elseif input.KeyCode == Enum.KeyCode.E then
        Config.ESP = not Config.ESP
        UpdateESP()
    end
end))

--==================================================
-- ANTI AFK
--==================================================

table.insert(Connections, Player.Idled:Connect(function()
    if not Running or not Config.AntiAFK then
        return
    end

    pcall(function()
        VirtualUser:CaptureController()
        VirtualUser:ClickButton2(Vector2.new())
    end)
end))

--==================================================
-- CONFIG MANAGER
--==================================================

local ConfigFolder = "ApeVanguard"
local ConfigPath = ConfigFolder .. "/Configs"
local SelectedConfig
local ConfigDropdown

local function FileSystemAvailable()
    return type(makefolder) == "function"
        and type(isfolder) == "function"
        and type(writefile) == "function"
        and type(readfile) == "function"
        and type(listfiles) == "function"
end

local function PrepareFolders()
    if not FileSystemAvailable() then
        return false
    end

    pcall(function()
        if not isfolder(ConfigFolder) then
            makefolder(ConfigFolder)
        end

        if not isfolder(ConfigPath) then
            makefolder(ConfigPath)
        end
    end)

    return isfolder(ConfigPath)
end

local function SanitizeName(name)
    if type(name) ~= "string" then
        return nil
    end

    name = name:gsub("^%s+", ""):gsub("%s+$", "")
    name = name:gsub("[^%w_%- ]", "")
    name = name:gsub("%s+", "_"):sub(1, 40)

    return name ~= "" and name or nil
end

local function GetConfigFiles()
    if not PrepareFolders() then
        return {}
    end

    local files = {}
    local ok, result = pcall(listfiles, ConfigPath)

    if not ok or type(result) ~= "table" then
        return files
    end

    for _, path in ipairs(result) do
        local name = path:match("([^/\\]+)%.json$")

        if name then
            table.insert(files, name)
        end
    end

    table.sort(files)
    return files
end

local function RefreshConfigList()
    local files = GetConfigFiles()

    if ConfigDropdown then
        pcall(function()
            ConfigDropdown:SetValues(files)
        end)
    end

    return files
end

local function SaveConfig(name)
    if not PrepareFolders() then
        Notify("Configurações", "Salvamento não suportado pelo executor.", 5)
        return
    end

    name = SanitizeName(name)

    if not name then
        Notify("Configurações", "Digite um nome válido.", 4)
        return
    end

    local encoded = HttpService:JSONEncode(Config)
    local path = ConfigPath .. "/" .. name .. ".json"

    local ok, err = pcall(writefile, path, encoded)

    if not ok then
        Notify("Erro", tostring(err), 5)
        return
    end

    SelectedConfig = name
    RefreshConfigList()

    Notify("Configurações", "Salvo: " .. name, 4)
end

local function LoadConfig(name)
    if not PrepareFolders() then
        Notify("Erro", "Sistema de arquivos indisponível.", 4)
        return
    end

    name = SanitizeName(name)

    if not name then
        Notify("Configurações", "Selecione uma configuração.", 4)
        return
    end

    local path = ConfigPath .. "/" .. name .. ".json"

    if type(isfile) == "function" and not isfile(path) then
        Notify("Erro", "Arquivo não encontrado.", 4)
        return
    end

    local ok, content = pcall(readfile, path)

    if not ok then
        Notify("Erro", "Não foi possível ler o arquivo.", 4)
        return
    end

    local decoded, data = pcall(function()
        return HttpService:JSONDecode(content)
    end)

    if not decoded or type(data) ~= "table" then
        Notify("Erro", "Configuração inválida.", 4)
        return
    end

    for key, defaultValue in pairs(Defaults) do
        if type(data[key]) == type(defaultValue) then
            Config[key] = data[key]
        end
    end

    SelectedConfig = name

    for configKey, optionKey in pairs({
        ESP = "ESP",
        Fullbright = "Fullbright",
        ForceFOV = "FOV",
        FOV = "FOVValue",
        Speed = "Speed",
        SpeedValue = "SpeedValue",
        Jump = "Jump",
        JumpValue = "JumpValue",
        AirSpeed = "AirSpeed",
        AirSpeedValue = "AirSpeedValue",
        AirControl = "AirControl",
        Noclip = "Noclip",
        WallClimb = "WallClimb",
        ClimbSpeed = "ClimbSpeed",
        DashSpeed = "DashSpeed",
        DashCooldown = "DashCooldown",
        AntiAFK = "AntiAFK",
        FPSBoost = "FPSBoost",
        RemoveTextures = "Textures",
        RemoveDecals = "Decals",
        DisableShadows = "Shadows",
        DisableParticles = "Particles",
        DisableFog = "Fog",
        FPSCounter = "FPSCounter"
    }) do
        local option = Fluent.Options[optionKey]

        if option and option.SetValue then
            pcall(function()
                option:SetValue(Config[configKey])
            end)
        end
    end

    ApplyLighting()
    ApplyGraphics()
    SetNoclip(Config.Noclip)
    CreateFPSCounter()
    UpdateESP()

    Notify("Configurações", "Carregado: " .. name, 4)
end

local function DeleteConfig(name)
    if type(delfile) ~= "function" then
        Notify("Erro", "Exclusão não suportada pelo executor.", 4)
        return
    end

    name = SanitizeName(name)

    if not name then
        Notify("Configurações", "Selecione uma configuração.", 4)
        return
    end

    local path = ConfigPath .. "/" .. name .. ".json"

    local ok, err = pcall(delfile, path)

    if not ok then
        Notify("Erro", tostring(err), 4)
        return
    end

    if SelectedConfig == name then
        SelectedConfig = nil
    end

    RefreshConfigList()
    Notify("Configurações", "Excluído: " .. name, 4)
end

--==================================================
-- VISUAL TAB
--==================================================

Tabs.Visual:AddSection("ESP")

Tabs.Visual:AddToggle("ESP", {
    Title = "ESP de NPCs",
    Default = Config.ESP,
    Callback = function(value)
        Config.ESP = value

        if not value then
            RemoveESP()
        else
            UpdateESP()
        end
    end
})

Tabs.Visual:AddSection("Lighting")

Tabs.Visual:AddToggle("Fullbright", {
    Title = "Fullbright",
    Default = Config.Fullbright,
    Callback = function(value)
        Config.Fullbright = value
        ApplyLighting()
    end
})

Tabs.Visual:AddToggle("FOV", {
    Title = "Forçar FOV",
    Default = Config.ForceFOV,
    Callback = function(value)
        Config.ForceFOV = value

        if not value and Workspace.CurrentCamera then
            Workspace.CurrentCamera.FieldOfView = OriginalFOV
        end
    end
})

Tabs.Visual:AddSlider("FOVValue", {
    Title = "FOV",
    Default = Config.FOV,
    Min = 40,
    Max = 120,
    Rounding = 0,
    Callback = function(value)
        Config.FOV = value
    end
})

--==================================================
-- PLAYER TAB
--==================================================

Tabs.Player:AddSection("Movement")

Tabs.Player:AddToggle("Speed", {
    Title = "Speed",
    Default = Config.Speed,
    Callback = function(value)
        Config.Speed = value

        if not value then
            RestoreSpeed()
        end
    end
})

Tabs.Player:AddSlider("SpeedValue", {
    Title = "Velocidade",
    Default = Config.SpeedValue,
    Min = 16,
    Max = 200,
    Rounding = 0,
    Callback = function(value)
        Config.SpeedValue = value
    end
})

Tabs.Player:AddToggle("Jump", {
    Title = "Super Jump",
    Default = Config.Jump,
    Callback = function(value)
        Config.Jump = value

        if not value then
            RestoreJump()
        end
    end
})

Tabs.Player:AddSlider("JumpValue", {
    Title = "Força do pulo",
    Default = Config.JumpValue,
    Min = 50,
    Max = 300,
    Rounding = 0,
    Callback = function(value)
        Config.JumpValue = value
    end
})

Tabs.Player:AddToggle("AirSpeed", {
    Title = "Air Speed",
    Default = Config.AirSpeed,
    Callback = function(value)
        Config.AirSpeed = value
    end
})

Tabs.Player:AddSlider("AirSpeedValue", {
    Title = "Velocidade no ar",
    Default = Config.AirSpeedValue,
    Min = 16,
    Max = 200,
    Rounding = 0,
    Callback = function(value)
        Config.AirSpeedValue = value
    end
})

Tabs.Player:AddToggle("AirControl", {
    Title = "Air Control",
    Default = Config.AirControl,
    Callback = function(value)
        Config.AirControl = value
    end
})

--==================================================
-- MOVEMENT TAB
--==================================================

Tabs.Movement:AddSection("Dash")

Tabs.Movement:AddSlider("DashSpeed", {
    Title = "Dash Speed",
    Default = Config.DashSpeed,
    Min = 50,
    Max = 300,
    Rounding = 0,
    Callback = function(value)
        Config.DashSpeed = value
    end
})

Tabs.Movement:AddSlider("DashCooldown", {
    Title = "Dash Cooldown",
    Default = Config.DashCooldown,
    Min = 0,
    Max = 5,
    Rounding = 1,
    Callback = function(value)
        Config.DashCooldown = value
    end
})

Tabs.Movement:AddButton({
    Title = "Executar Dash",
    Description = "Atalho: Q",
    Callback = Dash
})

Tabs.Movement:AddSection("Noclip")

Tabs.Movement:AddToggle("Noclip", {
    Title = "Noclip",
    Default = Config.Noclip,
    Callback = function(value)
        SetNoclip(value)
    end
})

Tabs.Movement:AddSection("Wall Climb")

Tabs.Movement:AddToggle("WallClimb", {
    Title = "Wall Climb",
    Default = Config.WallClimb,
    Callback = function(value)
        Config.WallClimb = value
    end
})

Tabs.Movement:AddSlider("ClimbSpeed", {
    Title = "Climb Speed",
    Default = Config.ClimbSpeed,
    Min = 10,
    Max = 150,
    Rounding = 0,
    Callback = function(value)
        Config.ClimbSpeed = value
    end
})

Tabs.Movement:AddParagraph({
    Title = "Atalhos",
    Content = "Q = Dash\nN = Noclip\nE = ESP\nSpace + movimento contra a parede = Wall Climb"
})

--==================================================
-- SURVIVAL TAB
--==================================================

Tabs.Survival:AddToggle("AntiAFK", {
    Title = "Anti AFK",
    Default = Config.AntiAFK,
    Callback = function(value)
        Config.AntiAFK = value
    end
})

--==================================================
-- PERFORMANCE TAB
--==================================================

Tabs.Performance:AddToggle("FPSBoost", {
    Title = "FPS Boost",
    Default = Config.FPSBoost,
    Callback = function(value)
        Config.FPSBoost = value
        ApplyGraphics()
    end
})

Tabs.Performance:AddToggle("Textures", {
    Title = "Remove Textures",
    Default = Config.RemoveTextures,
    Callback = function(value)
        Config.RemoveTextures = value
        ApplyGraphics()
    end
})

Tabs.Performance:AddToggle("Decals", {
    Title = "Remove Decals",
    Default = Config.RemoveDecals,
    Callback = function(value)
        Config.RemoveDecals = value
        ApplyGraphics()
    end
})

Tabs.Performance:AddToggle("Shadows", {
    Title = "Disable Shadows",
    Default = Config.DisableShadows,
    Callback = function(value)
        Config.DisableShadows = value
        ApplyLighting()
    end
})

Tabs.Performance:AddToggle("Particles", {
    Title = "Disable Particles",
    Default = Config.DisableParticles,
    Callback = function(value)
        Config.DisableParticles = value
        ApplyGraphics()
    end
})

Tabs.Performance:AddToggle("Fog", {
    Title = "Disable Fog",
    Default = Config.DisableFog,
    Callback = function(value)
        Config.DisableFog = value
        ApplyLighting()
    end
})

Tabs.Performance:AddToggle("FPSCounter", {
    Title = "FPS Counter",
    Default = Config.FPSCounter,
    Callback = function(value)
        Config.FPSCounter = value
        CreateFPSCounter()
    end
})

--==================================================
-- CONFIGURATION TAB
--==================================================

Tabs.Configurations:AddSection("Gerenciador de configurações")

Tabs.Configurations:AddInput("ConfigNameInput", {
    Title = "Nome da configuração",
    Default = "",
    Placeholder = "MinhaConfig",
    Numeric = false,
    Finished = false
})

Tabs.Configurations:AddDropdown("ConfigSelector", {
    Title = "Selecionar configuração",
    Values = GetConfigFiles(),
    Multi = false,
    Default = nil,
    Callback = function(value)
        SelectedConfig = value
    end
})

ConfigDropdown = Fluent.Options.ConfigSelector

Tabs.Configurations:AddButton({
    Title = "Salvar configuração",
    Callback = function()
        local option = Fluent.Options.ConfigNameInput
        SaveConfig(option and option.Value or "")
    end
})

Tabs.Configurations:AddButton({
    Title = "Carregar configuração",
    Callback = function()
        LoadConfig(SelectedConfig)
    end
})

Tabs.Configurations:AddButton({
    Title = "Excluir configuração",
    Callback = function()
        DeleteConfig(SelectedConfig)
    end
})

Tabs.Configurations:AddButton({
    Title = "Atualizar lista",
    Callback = function()
        local files = RefreshConfigList()
        Notify("Configurações", #files .. " configuração(ões) encontrada(s).", 4)
    end
})

Tabs.Configurations:AddButton({
    Title = "Restaurar padrões",
    Callback = function()
        for key, value in pairs(Defaults) do
            Config[key] = value
        end

        for configKey, optionKey in pairs({
            ESP = "ESP",
            Fullbright = "Fullbright",
            ForceFOV = "FOV",
            FOV = "FOVValue",
            Speed = "Speed",
            SpeedValue = "SpeedValue",
            Jump = "Jump",
            JumpValue = "JumpValue",
            AirSpeed = "AirSpeed",
            AirSpeedValue = "AirSpeedValue",
            AirControl = "AirControl",
            Noclip = "Noclip",
            WallClimb = "WallClimb",
            ClimbSpeed = "ClimbSpeed",
            DashSpeed = "DashSpeed",
            DashCooldown = "DashCooldown",
            AntiAFK = "AntiAFK",
            FPSBoost = "FPSBoost",
            RemoveTextures = "Textures",
            RemoveDecals = "Decals",
            DisableShadows = "Shadows",
            DisableParticles = "Particles",
            DisableFog = "Fog",
            FPSCounter = "FPSCounter"
        }) do
            local option = Fluent.Options[optionKey]

            if option and option.SetValue then
                pcall(function()
                    option:SetValue(Config[configKey])
                end)
            end
        end

        RestoreMovement()
        RestoreNoclip()
        RestoreGraphics()
        ApplyLighting()
        CreateFPSCounter()
        RemoveESP()

        Notify("APE VANGUARD", "Padrões restaurados.", 4)
    end
})

--==================================================
-- CLEANUP
--==================================================

local function Cleanup()
    if not Running then
        return
    end

    Running = false

    Config.Speed = false
    Config.Jump = false
    Config.Noclip = false
    Config.WallClimb = false
    Config.ESP = false

    RestoreMovement()
    RestoreNoclip()
    RestoreGraphics()
    RemoveESP()

    Config.Fullbright = false
    Config.DisableShadows = false
    Config.DisableFog = false

    ApplyLighting()

    if Workspace.CurrentCamera then
        Workspace.CurrentCamera.FieldOfView = OriginalFOV
    end

    if DashGui then
        DashGui:Destroy()
    end

    if FPSGui then
        FPSGui:Destroy()
    end

    for _, connection in ipairs(Connections) do
        pcall(function()
            connection:Disconnect()
        end)
    end

    table.clear(Connections)

    pcall(function()
        Fluent:Destroy()
    end)

    Env.APE_VANGUARD_CLEANUP = nil
end

Env.APE_VANGUARD_CLEANUP = Cleanup

--==================================================
-- INITIALIZATION
--==================================================

ApplyLighting()
ApplyGraphics()
RefreshConfigList()

Window:SelectTab(1)

Notify(
    "APE VANGUARD HUB",
    "V7.1 CORRECTED carregado!",
    6
)

print("[APE VANGUARD] V7.1 CORRECTED LOADED")
