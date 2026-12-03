(Este script foi desenvolvido pelo k4 para jogos de gorilla tag este script n foi pensado para jogos universais de gorila tag mas pega em alguns)
se você está vendo esse read me você e muito besta pra pegar esse script modificar e coloca seus créditos por que é muito simples tenha vergonha na cara vc e um skid de bosta 


repeat task.wait() until game:IsLoaded()

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local UserInputService = game:GetService("UserInputService")
local VirtualUser = game:GetService("VirtualUser")
local HttpService = game:GetService("HttpService")
local Workspace = game:GetService("Workspace")

local LocalPlayer = Players.LocalPlayer

--==================================================
-- ENVIRONMENT
--==================================================

local Env = getgenv and getgenv() or _G

if Env.APE_VANGUARD_CLEANUP then
    pcall(Env.APE_VANGUARD_CLEANUP)
end

local Running = true
local Connections = {}
local Highlights = {}
local OriginalCollision = {}
local OriginalGraphics = {}
local OriginalMovement = {}
local GraphicsObjects = {}

--==================================================
-- CONFIGURATION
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
    AirControl = true,

    Noclip = false,

    WallClimb = false,
    ClimbSpeed = 35,

    DashSpeed = 150,
    DashCooldown = 0.5,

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

local function ResetTable(target, source)
    table.clear(target)

    for key, value in pairs(source) do
        target[key] = value
    end
end

--==================================================
-- NOTIFICATIONS
--==================================================

local Fluent

local function Notify(title, content, duration)
    if Fluent then
        pcall(function()
            Fluent:Notify({
                Title = title,
                Content = content,
                Duration = duration or 4
            })
        end)
    end
end

--==================================================
-- FLUENT LIBRARY
--==================================================

local success, result = pcall(function()
    return loadstring(game:HttpGet(
        "https://github.com/dawid-scripts/Fluent/releases/latest/download/main.lua"
    ))()
end)

if not success or not result then
    warn("[APE VANGUARD] Failed to load Fluent.")
    return
end

Fluent = result

local Window = Fluent:CreateWindow({
    Title = "APE VANGUARD HUB",
    SubTitle = "V7.1 ULTIMATE",
    TabWidth = 160,
    Size = UDim2.fromOffset(580, 460),
    Acrylic = false,
    Theme = "Dark",
    MinimizeKey = Enum.KeyCode.RightControl
})

--==================================================
-- TABS
--==================================================

local Tabs = {
    Visual = Window:AddTab({
        Title = "Visual & ESP",
        Icon = "eye"
    }),

    Player = Window:AddTab({
        Title = "Player",
        Icon = "user"
    }),

    Movement = Window:AddTab({
        Title = "Movement",
        Icon = "zap"
    }),

    Survival = Window:AddTab({
        Title = "Sobrevivência",
        Icon = "shield"
    }),

    Performance = Window:AddTab({
        Title = "Performance",
        Icon = "gauge"
    }),

    Configurations = Window:AddTab({
        Title = "Configurações",
        Icon = "settings"
    })
}

--==================================================
-- CHARACTER SYSTEM
--==================================================

local Character
local Humanoid
local RootPart

local function GetCharacter()
    Character = LocalPlayer.Character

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
end

local function RestoreMovement()
    if not Humanoid or not Humanoid.Parent then
        return
    end

    if OriginalMovement.WalkSpeed then
        Humanoid.WalkSpeed = OriginalMovement.WalkSpeed
    end

    if OriginalMovement.UseJumpPower ~= nil then
        Humanoid.UseJumpPower = OriginalMovement.UseJumpPower
    end

    if OriginalMovement.JumpPower then
        Humanoid.JumpPower = OriginalMovement.JumpPower
    end

    if OriginalMovement.JumpHeight then
        Humanoid.JumpHeight = OriginalMovement.JumpHeight
    end
end

local function OnCharacterAdded(char)
    Character = char

    task.wait(1)

    if not Running then
        return
    end

    GetCharacter()
    SaveMovement()

    if Config.Noclip then
        table.clear(OriginalCollision)
    end
end

table.insert(Connections, LocalPlayer.CharacterAdded:Connect(OnCharacterAdded))

if LocalPlayer.Character then
    OnCharacterAdded(LocalPlayer.Character)
end

--==================================================
-- ESP SYSTEM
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
    for _, player in ipairs(Players:GetPlayers()) do
        if player.Character == model then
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
    highlight.FillColor = Color3.fromRGB(255, 50, 50)
    highlight.OutlineColor = Color3.fromRGB(255, 255, 255)
    highlight.FillTransparency = 0.65
    highlight.OutlineTransparency = 0
    highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
    highlight.Adornee = model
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

--==================================================
-- FULLBRIGHT & LIGHTING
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

    if Config.Fullbright or Config.DisableFog then
        Lighting.FogEnd = 100000
    else
        Lighting.FogEnd = OriginalLighting.FogEnd
    end
end

--==================================================
-- NOC CLIP
--==================================================

local function SetNoclip(enabled)
    Config.Noclip = enabled

    if not enabled then
        for part, original in pairs(OriginalCollision) do
            if part and part.Parent then
                pcall(function()
                    part.CanCollide = original
                end)
            end
        end

        table.clear(OriginalCollision)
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
-- GRAPHICS OPTIMIZATION
--==================================================

local function SaveProperty(object, property)
    if not OriginalGraphics[object] then
        OriginalGraphics[object] = {}
    end

    if OriginalGraphics[object][property] == nil then
        local success, value = pcall(function()
            return object[property]
        end)

        if success then
            OriginalGraphics[object][property] = value
        end
    end
end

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

local function ApplyGraphics()
    RestoreGraphics()

    for _, object in ipairs(Workspace:GetDescendants()) do
        if Config.FPSBoost then
            if object:IsA("BasePart") then
                SaveProperty(object, "Material")
                SaveProperty(object, "Reflectance")

                object.Material = Enum.Material.SmoothPlastic
                object.Reflectance = 0
            end
        end

        if Config.RemoveTextures then
            if object:IsA("Texture") or object:IsA("Decal") then
                SaveProperty(object, "Transparency")
                object.Transparency = 1
            end
        end

        if Config.RemoveDecals and object:IsA("Decal") then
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
-- DASH SYSTEM
--==================================================

local LastDash = 0

local function Dash()
    if not GetCharacter() then
        return
    end

    if os.clock() - LastDash < Config.DashCooldown then
        return
    end

    LastDash = os.clock()

    local camera = Workspace.CurrentCamera

    if not camera then
        return
    end

    local direction = camera.CFrame.LookVector
    local horizontal = Vector3.new(direction.X, 0, direction.Z)

    if horizontal.Magnitude <= 0 then
        return
    end

    horizontal = horizontal.Unit

    local currentVelocity = RootPart.AssemblyLinearVelocity

    RootPart.AssemblyLinearVelocity = Vector3.new(
        horizontal.X * Config.DashSpeed,
        currentVelocity.Y,
        horizontal.Z * Config.DashSpeed
    )
end

--==================================================
-- MOBILE DASH BUTTON
--==================================================

local DashGui

local function CreateDashButton()
    if not UserInputService.TouchEnabled then
        return
    end

    local playerGui = LocalPlayer:WaitForChild("PlayerGui")

    if playerGui:FindFirstChild("APE_DASH_GUI") then
        playerGui.APE_DASH_GUI:Destroy()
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
    button.BackgroundTransparency = 0.1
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
-- WALL CLIMB
--==================================================

local function WallClimb()
    if not Config.WallClimb or not GetCharacter() then
        return
    end

    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.FilterDescendantsInstances = {Character}

    local camera = Workspace.CurrentCamera

    if not camera then
        return
    end

    local direction = camera.CFrame.LookVector * 3

    local result = Workspace:Raycast(
        RootPart.Position,
        direction,
        params
    )

    if result then
        local velocity = RootPart.AssemblyLinearVelocity

        RootPart.AssemblyLinearVelocity = Vector3.new(
            velocity.X,
            Config.ClimbSpeed,
            velocity.Z
        )
    end
end

--==================================================
-- FPS COUNTER
--==================================================

local FPS = 0
local FrameCount = 0
local LastFPSUpdate = os.clock()

local FPSGui
local FPSLabel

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
    FPSGui.Parent = LocalPlayer:WaitForChild("PlayerGui")

    FPSLabel = Instance.new("TextLabel")
    FPSLabel.Size = UDim2.fromOffset(150, 35)
    FPSLabel.Position = UDim2.fromOffset(15, 15)
    FPSLabel.BackgroundColor3 = Color3.fromRGB(20, 20, 25)
    FPSLabel.BackgroundTransparency = 0.15
    FPSLabel.TextColor3 = Color3.fromRGB(100, 255, 140)
    FPSLabel.TextSize = 16
    FPSLabel.Font = Enum.Font.GothamBold
    FPSLabel.Text = "FPS: --"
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

    local now = os.clock()

    if now - LastFPSUpdate >= 1 then
        FPS = FrameCount
        FrameCount = 0
        LastFPSUpdate = now

        if FPSLabel then
            FPSLabel.Text = "FPS: " .. tostring(FPS)
        end
    end
end))

--==================================================
-- ANTI AFK
--==================================================

table.insert(Connections, LocalPlayer.Idled:Connect(function()
    if not Running or not Config.AntiAFK then
        return
    end

    pcall(function()
        VirtualUser:CaptureController()
        VirtualUser:ClickButton2(Vector2.new())
    end)
end))

--==================================================
-- INPUT
--==================================================

table.insert(Connections, UserInputService.InputBegan:Connect(function(input, processed)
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
-- MOVEMENT LOOP
--==================================================

local SpeedApplied = false
local JumpApplied = false

table.insert(Connections, RunService.Heartbeat:Connect(function()
    if not Running then
        return
    end

    if not GetCharacter() then
        return
    end

    -- SPEED
    if Config.Speed then
        Humanoid.WalkSpeed = Config.SpeedValue
        SpeedApplied = true
    elseif SpeedApplied then
        RestoreMovement()
        SpeedApplied = false
    end

    -- JUMP
    if Config.Jump then
        Humanoid.UseJumpPower = true
        Humanoid.JumpPower = Config.JumpValue
        JumpApplied = true
    elseif JumpApplied then
        RestoreMovement()
        JumpApplied = false
    end

    -- AIR SPEED
    if Config.AirSpeed and Humanoid.FloorMaterial == Enum.Material.Air then
        local velocity = RootPart.AssemblyLinearVelocity
        local direction = Humanoid.MoveDirection

        if direction.Magnitude > 0 then
            RootPart.AssemblyLinearVelocity = Vector3.new(
                direction.X * Config.AirSpeedValue,
                velocity.Y,
                direction.Z * Config.AirSpeedValue
            )
        end
    end

    -- AIR CONTROL
    if Config.AirControl and Humanoid.FloorMaterial == Enum.Material.Air then
        local direction = Humanoid.MoveDirection

        if direction.Magnitude > 0 then
            local velocity = RootPart.AssemblyLinearVelocity

            RootPart.AssemblyLinearVelocity = Vector3.new(
                direction.X * math.max(velocity.Magnitude, 0),
                velocity.Y,
                direction.Z * math.max(velocity.Magnitude, 0)
            )
        end
    end

    -- NOCLIP
    UpdateNoclip()

    -- WALL CLIMB
    WallClimb()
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

    if not camera then
        return
    end

    if Config.ForceFOV then
        camera.FieldOfView = Config.FOV
    end
end))

--==================================================
-- ESP SCANNER
--==================================================

task.spawn(function()
    while Running do
        if Config.ESP then
            pcall(UpdateESP)
        end

        task.wait(2)
    end
end)

--==================================================
-- CONFIGURATION MANAGER
--==================================================

local ConfigFolder = "ApeVanguard"
local ConfigPath = ConfigFolder .. "/Configs"

local SelectedConfig = nil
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
    name = name:gsub("%s+", "_")
    name = name:sub(1, 40)

    if name == "" then
        return nil
    end

    return name
end

local function GetConfigFiles()
    if not PrepareFolders() then
        return {}
    end

    local files = {}

    local success, result = pcall(listfiles, ConfigPath)

    if not success or type(result) ~= "table" then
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

local function UpdateDropdown()
    local files = GetConfigFiles()

    if ConfigDropdown then
        pcall(function()
            ConfigDropdown:SetValues(files)
        end)
    end

    return files
end

local function SaveNamedConfig(name)
    if not PrepareFolders() then
        Notify("Configurações", "Seu executor não oferece suporte ao salvamento de arquivos.", 5)
        return false
    end

    name = SanitizeName(name)

    if not name then
        Notify("Configurações", "Digite um nome válido.", 4)
        return false
    end

    local path = ConfigPath .. "/" .. name .. ".json"

    local success, encoded = pcall(function()
        return HttpService:JSONEncode(Config)
    end)

    if not success then
        Notify("Erro", "Não foi possível converter a configuração.", 4)
        return false
    end

    local saved, err = pcall(writefile, path, encoded)

    if not saved then
        Notify("Erro", tostring(err), 5)
        return false
    end

    SelectedConfig = name

    UpdateDropdown()

    Notify("Configurações", "Configuração salva: " .. name, 4)

    return true
end

local function LoadNamedConfig(name)
    if not PrepareFolders() then
        Notify("Erro", "Sistema de arquivos indisponível.", 4)
        return false
    end

    name = SanitizeName(name)

    if not name then
        Notify("Configurações", "Selecione uma configuração.", 4)
        return false
    end

    local path = ConfigPath .. "/" .. name .. ".json"

    if type(isfile) == "function" and not isfile(path) then
        Notify("Erro", "Configuração não encontrada.", 4)
        return false
    end

    local success, content = pcall(readfile, path)

    if not success then
        Notify("Erro", "Não foi possível ler o arquivo.", 4)
        return false
    end

    local decodedSuccess, data = pcall(function()
        return HttpService:JSONDecode(content)
    end)

    if not decodedSuccess or type(data) ~= "table" then
        Notify("Erro", "Arquivo de configuração inválido.", 4)
        return false
    end

    for key, defaultValue in pairs(Defaults) do
        if type(data[key]) == type(defaultValue) then
            Config[key] = data[key]
        end
    end

    SelectedConfig = name

    Notify("Configurações", "Carregando: " .. name, 4)

    return true
end

local function DeleteNamedConfig(name)
    if not PrepareFolders() or type(delfile) ~= "function" then
        Notify("Erro", "Seu executor não oferece suporte à exclusão de arquivos.", 5)
        return false
    end

    name = SanitizeName(name)

    if not name then
        Notify("Configurações", "Selecione uma configuração.", 4)
        return false
    end

    local path = ConfigPath .. "/" .. name .. ".json"

    local success, err = pcall(delfile, path)

    if not success then
        Notify("Erro", tostring(err), 5)
        return false
    end

    if SelectedConfig == name then
        SelectedConfig = nil
    end

    UpdateDropdown()

    Notify("Configurações", "Configuração excluída: " .. name, 4)

    return true
end

--==================================================
-- APPLY CONFIGURATION
--==================================================

local OptionMap = {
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
}

local function ApplyAllSettings()
    for configKey, optionKey in pairs(OptionMap) do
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

    if not Config.ESP then
        RemoveESP()
    else
        UpdateESP()
    end

    CreateFPSCounter()

    Notify("APE VANGUARD", "Configuração aplicada.", 4)
end

local function LoadAndApply(name)
    if LoadNamedConfig(name) then
        ApplyAllSettings()
    end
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
    Title = "Valor do FOV",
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

Tabs.Movement:AddParagraph({
    Title = "Atalhos",
    Content = "Q = Dash\nN = Noclip\nE = ESP\nRightControl = Minimizar interface"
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

Tabs.Performance:AddSection("FPS Boost")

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

Tabs.Configurations:AddParagraph({
    Title = "Configurações salvas",
    Content = "Crie configurações diferentes com nomes personalizados. Você pode carregar ou excluir cada uma individualmente."
})

Tabs.Configurations:AddInput("ConfigNameInput", {
    Title = "Nome da configuração",
    Default = "",
    Placeholder = "Exemplo: MinhaConfig",
    Numeric = false,
    Finished = false,
    Callback = function(value)
        -- Nome utilizado pelos botões abaixo.
    end
})

local ConfigNameInput = ""

local inputOption = Fluent.Options.ConfigNameInput

if inputOption then
    ConfigNameInput = inputOption.Value or ""
end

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
    Description = "Salva as configurações atuais com o nome digitado.",
    Callback = function()
        local option = Fluent.Options.ConfigNameInput
        local name = option and option.Value or ""

        SaveNamedConfig(name)
    end
})

Tabs.Configurations:AddButton({
    Title = "Carregar configuração selecionada",
    Callback = function()
        if not SelectedConfig then
            Notify("Configurações", "Selecione uma configuração primeiro.", 4)
            return
        end

        LoadAndApply(SelectedConfig)
    end
})

Tabs.Configurations:AddButton({
    Title = "Excluir configuração selecionada",
    Callback = function()
        if not SelectedConfig then
            Notify("Configurações", "Selecione uma configuração primeiro.", 4)
            return
        end

        DeleteNamedConfig(SelectedConfig)
    end
})

Tabs.Configurations:AddButton({
    Title = "Atualizar lista",
    Callback = function()
        local files = UpdateDropdown()

        Notify(
            "Configurações",
            tostring(#files) .. " configuração(ões) encontrada(s).",
            4
        )
    end
})

Tabs.Configurations:AddSection("Configuração padrão")

Tabs.Configurations:AddButton({
    Title = "Restaurar padrões",
    Description = "Desativa as funções e restaura os valores padrão.",
    Callback = function()
        ResetTable(Config, Defaults)
        ApplyAllSettings()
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

    Config.ESP = false
    Config.Noclip = false
    Config.WallClimb = false
    Config.Speed = false
    Config.Jump = false

    RemoveESP()
    SetNoclip(false)
    RestoreMovement()
    RestoreGraphics()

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

    print("[APE VANGUARD] Cleanup completed.")
end

Env.APE_VANGUARD_CLEANUP = Cleanup

--==================================================
-- INITIALIZATION
--==================================================

ApplyLighting()
ApplyGraphics()
UpdateDropdown()

Window:SelectTab(1)

Notify(
    "APE VANGUARD HUB",
    "V7.1 ULTIMATE carregado com sucesso!",
    6
)

print("APE VANGUARD HUB V7.1 ULTIMATE LOADED")
