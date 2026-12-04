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

--==================================================
-- CONFIGURATION
--==================================================
local Defaults = {
    ESP_Players = false,
    ESP_Monsters = false,
    ESP_NPCs = false,
    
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
    SpamDash = false,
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
            Fluent:Notify({ Title = title, Content = content, Duration = duration or 4 })
        end)
    end
end

--==================================================
-- FLUENT LIBRARY
--==================================================
local success, result = pcall(function()
    return loadstring(game:HttpGet("https://github.com/dawid-scripts/Fluent/releases/latest/download/main.lua"))()
end)

if not success or not result then
    warn("[APE VANGUARD] Failed to load Fluent.")
    return
end

Fluent = result

local Window = Fluent:CreateWindow({
    Title = "APE VANGUARD HUB",
    SubTitle = "V9.1 ESP EDITION",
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
    Visual = Window:AddTab({ Title = "Visual & ESP", Icon = "eye" }),
    Player = Window:AddTab({ Title = "Player", Icon = "user" }),
    Movement = Window:AddTab({ Title = "Movement", Icon = "zap" }),
    Survival = Window:AddTab({ Title = "Sobrevivência", Icon = "shield" }),
    Performance = Window:AddTab({ Title = "Performance", Icon = "gauge" }),
    Configurations = Window:AddTab({ Title = "Configurações", Icon = "settings" })
}

--==================================================
-- CHARACTER SYSTEM
--==================================================
local Character
local Humanoid
local RootPart

local function GetCharacter()
    Character = LocalPlayer.Character
    if not Character then return false end
    Humanoid = Character:FindFirstChildOfClass("Humanoid")
    RootPart = Character:FindFirstChild("HumanoidRootPart")
    return Humanoid ~= nil and RootPart ~= nil
end

local function SaveMovement()
    if not GetCharacter() then return end
    OriginalMovement = {
        WalkSpeed = Humanoid.WalkSpeed,
        JumpPower = Humanoid.JumpPower,
        JumpHeight = Humanoid.JumpHeight,
        UseJumpPower = Humanoid.UseJumpPower
    }
end

local function RestoreMovement()
    if not Humanoid or not Humanoid.Parent then return end
    if OriginalMovement.WalkSpeed then Humanoid.WalkSpeed = OriginalMovement.WalkSpeed end
    if OriginalMovement.UseJumpPower ~= nil then Humanoid.UseJumpPower = OriginalMovement.UseJumpPower end
    if OriginalMovement.JumpPower then Humanoid.JumpPower = OriginalMovement.JumpPower end
    if OriginalMovement.JumpHeight then Humanoid.JumpHeight = OriginalMovement.JumpHeight end
end

local function OnCharacterAdded(char)
    Character = char
    task.wait(1)
    if not Running then return end
    GetCharacter()
    SaveMovement()
    
    -- 🔥 CORREÇÃO DO BUG DE VELOCIDADE: Força o WalkSpeed se o jogo tentar resetar
    if Humanoid then
        table.insert(Connections, Humanoid:GetPropertyChangedSignal("WalkSpeed"):Connect(function()
            if Config.Speed and Running then
                if Humanoid.WalkSpeed ~= Config.SpeedValue then
                    Humanoid.WalkSpeed = Config.SpeedValue
                end
            end
        end))
    end

    if Config.Noclip then table.clear(OriginalCollision) end
end

table.insert(Connections, LocalPlayer.CharacterAdded:Connect(OnCharacterAdded))
if LocalPlayer.Character then OnCharacterAdded(LocalPlayer.Character) end

--==================================================
-- ESP SYSTEM (SEPARADO POR TIPO)
--==================================================
local function RemoveESP()
    for model, highlight in pairs(Highlights) do
        pcall(function() highlight:Destroy() end)
        Highlights[model] = nil
    end
end

-- Função para descobrir o que é o modelo (Player, Monstro ou NPC)
local function GetTargetType(model)
    -- 1. Verifica se é um Player
    for _, player in ipairs(Players:GetPlayers()) do
        if player.Character == model then return "Player" end
    end
    
    -- 2. Verifica se é Monstro por palavras no nome
    local name = model.Name:lower()
    if name:match("monster") or name:match("macaco") or name:match("enemy") or name:match("killer") or name:match("demon") or name:match("zombie") or name:match("ai") then
        return "Monster"
    end
    
    -- 3. Se não for nenhum dos dois, é NPC
    return "NPC"
end

local function AddESP(model)
    if not model:IsA("Model") or model == Character then return end
    if not model:FindFirstChildOfClass("Humanoid") or model.Humanoid.Health <= 0 then return end

    local targetType = GetTargetType(model)
    local shouldESP = false
    local espColor = Color3.fromRGB(255, 255, 255) -- Padrão Branco

    -- Verifica qual ESP está ligado
    if targetType == "Player" and Config.ESP_Players then
        shouldESP = true
        espColor = Color3.fromRGB(0, 150, 255) -- Azul para Players
    elseif targetType == "Monster" and Config.ESP_Monsters then
        shouldESP = true
        espColor = Color3.fromRGB(255, 0, 0) -- Vermelho para Monstros
    elseif targetType == "NPC" and Config.ESP_NPCs then
        shouldESP = true
        espColor = Color3.fromRGB(0, 255, 0) -- Verde para NPCs
    end

    if shouldESP then
        if not Highlights[model] then
            local h = Instance.new("Highlight")
            h.Name = "APE_ESP"
            h.FillColor = espColor
            h.OutlineColor = Color3.fromRGB(255, 255, 255)
            h.FillTransparency = 0.5
            h.OutlineTransparency = 0
            h.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
            h.Adornee = model
            h.Parent = model
            Highlights[model] = h
        else
            -- Atualiza a cor caso o tipo tenha mudado ou o toggle seja religado
            Highlights[model].FillColor = espColor
        end
    else
        -- Se o ESP específico foi desligado, remove o destaque
        if Highlights[model] then
            Highlights[model]:Destroy()
            Highlights[model] = nil
        end
    end
end

table.insert(Connections, Workspace.DescendantAdded:Connect(function(descendant)
    if Config.ESP_Players or Config.ESP_Monsters or Config.ESP_NPCs then
        if descendant:IsA("Model") then AddESP(descendant) 
        elseif descendant:IsA("Humanoid") and descendant.Parent:IsA("Model") then AddESP(descendant.Parent) end
    end
end))

local function UpdateESP()
    -- Limpa todos primeiro para atualizar as cores corretamente
    RemoveESP() 
    
    if not (Config.ESP_Players or Config.ESP_Monsters or Config.ESP_NPCs) then return end
    
    for _, object in ipairs(Workspace:GetDescendants()) do
        if object:IsA("Model") then AddESP(object) end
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
    FogEnd = Lighting.FogEnd,
    ShadowSoftness = Lighting.ShadowSoftness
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

    Lighting.GlobalShadows = (Config.Fullbright or Config.DisableShadows) and false or OriginalLighting.GlobalShadows
    Lighting.ShadowSoftness = (Config.Fullbright or Config.DisableShadows) and 0 or OriginalLighting.ShadowSoftness
    
    if Config.Fullbright or Config.DisableFog then 
        Lighting.FogEnd = 100000 
    else 
        Lighting.FogEnd = OriginalLighting.FogEnd 
    end
end

--==================================================
-- NOCLIP & FORCE SYSTEM
--==================================================
local function SetNoclip(enabled)
    Config.Noclip = enabled
    if not enabled then
        for part, original in pairs(OriginalCollision) do
            if part and part.Parent then
                pcall(function() part.CanCollide = original end)
            end
        end
        table.clear(OriginalCollision)
    end
end

local function UpdateNoclip()
    if not Config.Noclip or not GetCharacter() then return end
    for _, part in ipairs(Character:GetDescendants()) do
        if part:IsA("BasePart") then
            if OriginalCollision[part] == nil then OriginalCollision[part] = part.CanCollide end
            part.CanCollide = false
            if part.Anchored then part.Anchored = false end
        end
    end
end

--==================================================
-- GRAPHICS OPTIMIZATION
--==================================================
local function SaveProperty(object, property)
    if not OriginalGraphics[object] then OriginalGraphics[object] = {} end
    if OriginalGraphics[object][property] == nil then
        local success, value = pcall(function() return object[property] end)
        if success then OriginalGraphics[object][property] = value end
    end
end

local function RestoreGraphics()
    for object, properties in pairs(OriginalGraphics) do
        if object and object.Parent then
            for property, value in pairs(properties) do
                pcall(function() object[property] = value end)
            end
        end
    end
    table.clear(OriginalGraphics)
end

local function ApplyGraphicsToObject(object)
    if Config.FPSBoost and object:IsA("BasePart") then
        SaveProperty(object, "Material"); SaveProperty(object, "Reflectance")
        object.Material = Enum.Material.SmoothPlastic; object.Reflectance = 0
    end
    if Config.RemoveTextures and (object:IsA("Texture") or object:IsA("Decal")) then
        SaveProperty(object, "Transparency"); object.Transparency = 1
    end
    if Config.RemoveDecals and object:IsA("Decal") then
        SaveProperty(object, "Transparency"); object.Transparency = 1
    end
    if Config.DisableParticles and (object:IsA("ParticleEmitter") or object:IsA("Trail") or object:IsA("Smoke") or object:IsA("Fire") or object:IsA("Sparkles")) then
        SaveProperty(object, "Enabled"); object.Enabled = false
    end
end

local function ApplyGraphics()
    RestoreGraphics()
    for _, object in ipairs(Workspace:GetDescendants()) do
        ApplyGraphicsToObject(object)
    end
    ApplyLighting()
end

table.insert(Connections, Workspace.DescendantAdded:Connect(function(descendant)
    if Config.FPSBoost or Config.RemoveTextures or Config.RemoveDecals or Config.DisableParticles then
        ApplyGraphicsToObject(descendant)
    end
end))

--==================================================
-- DASH SYSTEM
--==================================================
local LastDash = 0

local function Dash()
    if not GetCharacter() then return end
    if os.clock() - LastDash < Config.DashCooldown then return end
    LastDash = os.clock()

    local camera = Workspace.CurrentCamera
    if not camera then return end

    local direction = camera.CFrame.LookVector
    local horizontal = Vector3.new(direction.X, 0, direction.Z)
    if horizontal.Magnitude <= 0 then return end
    horizontal = horizontal.Unit

    local bv = Instance.new("BodyVelocity")
    bv.Name = "APE_DASH_FORCE"
    bv.MaxForce = Vector3.new(math.huge, 0, math.huge)
    bv.Velocity = horizontal * Config.DashSpeed
    bv.Parent = RootPart

    task.delay(0.2, function() if bv then bv:Destroy() end end)
end

table.insert(Connections, RunService.Heartbeat:Connect(function()
    if Config.SpamDash and Running then Dash() end
end))

--==================================================
-- MOBILE DASH BUTTON
--==================================================
local DashGui
local function CreateDashButton()
    if not UserInputService.TouchEnabled then return end
    local playerGui = LocalPlayer:WaitForChild("PlayerGui")
    if playerGui:FindFirstChild("APE_DASH_GUI") then playerGui.APE_DASH_GUI:Destroy() end

    DashGui = Instance.new("ScreenGui")
    DashGui.Name = "APE_DASH_GUI"
    DashGui.ResetOnSpawn = false
    if gethui then DashGui.Parent = gethui() else DashGui.Parent = playerGui end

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
    if not Config.WallClimb or not GetCharacter() then return end
    if Config.Noclip then return end 

    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.FilterDescendantsInstances = {Character}
    local camera = Workspace.CurrentCamera
    if not camera then return end

    local direction = camera.CFrame.LookVector * 3
    local result = Workspace:Raycast(RootPart.Position, direction, params)

    if result then
        local velocity = RootPart.AssemblyLinearVelocity
        RootPart.AssemblyLinearVelocity = Vector3.new(velocity.X, Config.ClimbSpeed, velocity.Z)
    end
end

--==================================================
-- FPS COUNTER BLINDADO
--==================================================
local FPS = 0
local FrameCount = 0
local LastFPSUpdate = os.clock()
local FPSGui
local FPSLabel

local function CreateFPSCounter()
    if FPSGui then FPSGui:Destroy(); FPSGui = nil end
    if not Config.FPSCounter then return end

    FPSGui = Instance.new("ScreenGui")
    FPSGui.Name = "APE_FPS_COUNTER"
    FPSGui.ResetOnSpawn = false
    if gethui then FPSGui.Parent = gethui() else FPSGui.Parent = LocalPlayer:WaitForChild("PlayerGui") end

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

if LocalPlayer:FindFirstChild("PlayerGui") then
    table.insert(Connections, LocalPlayer.PlayerGui.ChildRemoved:Connect(function(child)
        if child.Name == "APE_FPS_COUNTER" and Config.FPSCounter then
            task.wait(0.1)
            CreateFPSCounter()
        end
    end))
end

table.insert(Connections, RunService.RenderStepped:Connect(function()
    if not Running or not Config.FPSCounter then return end
    FrameCount += 1
    local now = os.clock()
    if now - LastFPSUpdate >= 1 then
        FPS = FrameCount; FrameCount = 0; LastFPSUpdate = now
        if FPSLabel and FPSLabel.Parent then FPSLabel.Text = "FPS: " .. tostring(FPS) end
    end
end))

--==================================================
-- ANTI AFK
--==================================================
table.insert(Connections, LocalPlayer.Idled:Connect(function()
    if not Running or not Config.AntiAFK then return end
    pcall(function()
        VirtualUser:CaptureController()
        VirtualUser:ClickButton2(Vector2.new())
    end)
end))

--==================================================
-- INPUT
--==================================================
table.insert(Connections, UserInputService.InputBegan:Connect(function(input, processed)
    if processed or not Running then return end
    if input.KeyCode == Enum.KeyCode.Q then Dash()
    elseif input.KeyCode == Enum.KeyCode.N then SetNoclip(not Config.Noclip)
    elseif input.KeyCode == Enum.KeyCode.E then
        -- Desliga todos os ESPs ao mesmo tempo
        Config.ESP_Players = not Config.ESP_Players
        Config.ESP_Monsters = Config.ESP_Players
        Config.ESP_NPCs = Config.ESP_Players
        UpdateESP()
    end
end))

--==================================================
-- MOVEMENT & FORCE LOOP
--==================================================
table.insert(Connections, RunService.Stepped:Connect(function()
    if not Running then return end
    if not GetCharacter() then return end

    if Config.Speed then
        Humanoid.WalkSpeed = Config.SpeedValue
    end

    if Config.Jump then
        Humanoid.UseJumpPower = true
        Humanoid.JumpPower = Config.JumpValue
    end

    if Config.AirSpeed and Humanoid.FloorMaterial == Enum.Material.Air then
        local velocity = RootPart.AssemblyLinearVelocity
        local direction = Humanoid.MoveDirection
        if direction.Magnitude > 0 then
            RootPart.AssemblyLinearVelocity = Vector3.new(direction.X * Config.AirSpeedValue, velocity.Y, direction.Z * Config.AirSpeedValue)
        end
    end

    if Config.AirControl and Humanoid.FloorMaterial == Enum.Material.Air then
        local direction = Humanoid.MoveDirection
        if direction.Magnitude > 0 then
            local velocity = RootPart.AssemblyLinearVelocity
            RootPart.AssemblyLinearVelocity = Vector3.new(direction.X * math.max(velocity.Magnitude, 0), velocity.Y, direction.Z * math.max(velocity.Magnitude, 0))
        end
    end

    UpdateNoclip()
    WallClimb()
end))

--==================================================
-- FORCE FOV
--==================================================
local OriginalFOV = Workspace.CurrentCamera and Workspace.CurrentCamera.FieldOfView or 70
table.insert(Connections, RunService.RenderStepped:Connect(function()
    if not Running then return end
    local camera = Workspace.CurrentCamera
    if not camera then return end
    if Config.ForceFOV then camera.FieldOfView = Config.FOV end
end))

--==================================================
-- CONFIGURATION MANAGER
--==================================================
local ConfigFolder = "ApeVanguard"
local ConfigPath = ConfigFolder .. "/Configs"
local SelectedConfig = nil
local ConfigDropdown

local function FileSystemAvailable()
    return type(makefolder) == "function" and type(isfolder) == "function" and type(writefile) == "function" and type(readfile) == "function" and type(listfiles) == "function"
end

local function PrepareFolders()
    if not FileSystemAvailable() then return false end
    pcall(function()
        if not isfolder(ConfigFolder) then makefolder(ConfigFolder) end
        if not isfolder(ConfigPath) then makefolder(ConfigPath) end
    end)
    return isfolder(ConfigPath)
end

local function SanitizeName(name)
    if type(name) ~= "string" then return nil end
    name = name:gsub("^%s+", ""):gsub("%s+$", "")
    name = name:gsub("[^%w_%- ]", "")
    name = name:gsub("%s+", "_")
    name = name:sub(1, 40)
    if name == "" then return nil end
    return name
end

local function GetConfigFiles()
    if not PrepareFolders() then return {} end
    local files = {}
    local success, result = pcall(listfiles, ConfigPath)
    if not success or type(result) ~= "table" then return files end
    for _, path in ipairs(result) do
        local name = path:match("([^/\\]+)%.json$")
        if name then table.insert(files, name) end
    end
    table.sort(files)
    return files
end

local function UpdateDropdown()
    local files = GetConfigFiles()
    if ConfigDropdown then pcall(function() ConfigDropdown:SetValues(files) end) end
    return files
end

local function SaveNamedConfig(name)
    if not PrepareFolders() then Notify("Configurações", "Sem suporte a arquivos.", 5); return false end
    name = SanitizeName(name)
    if not name then Notify("Configurações", "Digite um nome válido.", 4); return false end

    local path = ConfigPath .. "/" .. name .. ".json"
    local success, encoded = pcall(function() return HttpService:JSONEncode(Config) end)
    if not success then Notify("Erro", "Falha ao converter.", 4); return false end

    local saved, err = pcall(writefile, path, encoded)
    if not saved then Notify("Erro", tostring(err), 5); return false end

    SelectedConfig = name
    UpdateDropdown()
    Notify("Configurações", "Configuração salva: " .. name, 4)
    return true
end

local function LoadNamedConfig(name)
    if not PrepareFolders() then Notify("Erro", "Sistema indisponível.", 4); return false end
    name = SanitizeName(name)
    if not name then Notify("Configurações", "Selecione uma config.", 4); return false end

    local path = ConfigPath .. "/" .. name .. ".json"
    if type(isfile) == "function" and not isfile(path) then Notify("Erro", "Não encontrada.", 4); return false end

    local success, content = pcall(readfile, path)
    if not success then Notify("Erro", "Falha ao ler.", 4); return false end

    local decodedSuccess, data = pcall(function() return HttpService:JSONDecode(content) end)
    if not decodedSuccess or type(data) ~= "table" then Notify("Erro", "Arquivo inválido.", 4); return false end

    for key, defaultValue in pairs(Defaults) do
        if type(data[key]) == type(defaultValue) then Config[key] = data[key] end
    end
    SelectedConfig = name
    Notify("Configurações", "Carregando: " .. name, 4)
    return true
end

local function DeleteNamedConfig(name)
    if not PrepareFolders() or type(delfile) ~= "function" then Notify("Erro", "Sem suporte.", 5); return false end
    name = SanitizeName(name)
    if not name then Notify("Configurações", "Selecione uma config.", 4); return false end

    local path = ConfigPath .. "/" .. name .. ".json"
    local success, err = pcall(delfile, path)
    if not success then Notify("Erro", tostring(err), 5); return false end

    if SelectedConfig == name then SelectedConfig = nil end
    UpdateDropdown()
    Notify("Configurações", "Excluída: " .. name, 4)
    return true
end

local OptionMap = {
    ESP_Players = "ESP_Players", ESP_Monsters = "ESP_Monsters", ESP_NPCs = "ESP_NPCs",
    Fullbright = "Fullbright", ForceFOV = "FOV", FOV = "FOVValue",
    Speed = "Speed", SpeedValue = "SpeedValue", Jump = "Jump", JumpValue = "JumpValue",
    AirSpeed = "AirSpeed", AirSpeedValue = "AirSpeedValue", AirControl = "AirControl",
    Noclip = "Noclip", WallClimb = "WallClimb", ClimbSpeed = "ClimbSpeed",
    DashSpeed = "DashSpeed", DashCooldown = "DashCooldown", SpamDash = "SpamDash",
    AntiAFK = "AntiAFK", FPSBoost = "FPSBoost", RemoveTextures = "Textures",
    RemoveDecals = "Decals", DisableShadows = "Shadows", DisableParticles = "Particles",
    DisableFog = "Fog", FPSCounter = "FPSCounter"
}

local function ApplyAllSettings()
    for configKey, optionKey in pairs(OptionMap) do
        local option = Fluent.Options[optionKey]
        if option and option.SetValue then
            pcall(function() option:SetValue(Config[configKey]) end)
        end
    end
    ApplyLighting()
    ApplyGraphics()
    SetNoclip(Config.Noclip)
    UpdateESP()
    CreateFPSCounter()
    Notify("APE VANGUARD", "Configuração aplicada.", 4)
end

local function LoadAndApply(name)
    if LoadNamedConfig(name) then ApplyAllSettings() end
end

--==================================================
-- MENU TABS (UI)
--==================================================
Tabs.Visual:AddSection("ESP Separado")

Tabs.Visual:AddToggle("ESP_Players", { Title = "ESP de Players (Azul)", Default = Config.ESP_Players, Callback = function(value) 
    Config.ESP_Players = value
    UpdateESP()
end })

Tabs.Visual:AddToggle("ESP_Monsters", { Title = "ESP de Monstros (Vermelho)", Default = Config.ESP_Monsters, Callback = function(value) 
    Config.ESP_Monsters = value
    UpdateESP()
end })

Tabs.Visual:AddToggle("ESP_NPCs", { Title = "ESP de NPCs (Verde)", Default = Config.ESP_NPCs, Callback = function(value) 
    Config.ESP_NPCs = value
    UpdateESP()
end })

Tabs.Visual:AddSection("Lighting")
Tabs.Visual:AddToggle("Fullbright", { Title = "Fullbright", Default = Config.Fullbright, Callback = function(value) Config.Fullbright = value; ApplyLighting() end })
Tabs.Visual:AddToggle("FOV", { Title = "Forçar FOV", Default = Config.ForceFOV, Callback = function(value) Config.ForceFOV = value; if not value and Workspace.CurrentCamera then Workspace.CurrentCamera.FieldOfView = OriginalFOV end end })
Tabs.Visual:AddSlider("FOVValue", { Title = "Valor do FOV", Default = Config.FOV, Min = 40, Max = 120, Rounding = 0, Callback = function(value) Config.FOV = value end })

Tabs.Player:AddSection("Movement")
Tabs.Player:AddToggle("Speed", { Title = "Speed (Forçado Anti-Bug)", Default = Config.Speed, Callback = function(value) Config.Speed = value end })
Tabs.Player:AddSlider("SpeedValue", { Title = "Velocidade", Default = Config.SpeedValue, Min = 16, Max = 200, Rounding = 0, Callback = function(value) Config.SpeedValue = value end })
Tabs.Player:AddToggle("Jump", { Title = "Super Jump", Default = Config.Jump, Callback = function(value) Config.Jump = value end })
Tabs.Player:AddSlider("JumpValue", { Title = "Força do pulo", Default = Config.JumpValue, Min = 50, Max = 300, Rounding = 0, Callback = function(value) Config.JumpValue = value end })
Tabs.Player:AddToggle("AirSpeed", { Title = "Air Speed", Default = Config.AirSpeed, Callback = function(value) Config.AirSpeed = value end })
Tabs.Player:AddSlider("AirSpeedValue", { Title = "Velocidade no ar", Default = Config.AirSpeedValue, Min = 16, Max = 200, Rounding = 0, Callback = function(value) Config.AirSpeedValue = value end })
Tabs.Player:AddToggle("AirControl", { Title = "Air Control", Default = Config.AirControl, Callback = function(value) Config.AirControl = value end })

Tabs.Movement:AddSection("Dash (Forçado + Spam)")
Tabs.Movement:AddToggle("SpamDash", { Title = "Spam Dash (Infinito)", Default = Config.SpamDash, Callback = function(value) Config.SpamDash = value end })
Tabs.Movement:AddSlider("DashSpeed", { Title = "Dash Speed", Default = Config.DashSpeed, Min = 50, Max = 300, Rounding = 0, Callback = function(value) Config.DashSpeed = value end })
Tabs.Movement:AddSlider("DashCooldown", { Title = "Dash Cooldown", Default = Config.DashCooldown, Min = 0, Max = 5, Rounding = 1, Callback = function(value) Config.DashCooldown = value end })
Tabs.Movement:AddButton({ Title = "Executar Dash", Description = "Atalho: Q", Callback = Dash })

Tabs.Movement:AddSection("Noclip")
Tabs.Movement:AddToggle("Noclip", { Title = "Noclip Anti-Catch", Default = Config.Noclip, Callback = function(value) SetNoclip(value) end })
Tabs.Movement:AddParagraph({ Title = "Atalhos", Content = "Q = Dash\nN = Noclip\nE = Liga/Desliga Todos os ESPs\nRightControl = Minimizar" })

Tabs.Movement:AddSection("Wall Climb")
Tabs.Movement:AddToggle("WallClimb", { Title = "Wall Climb", Default = Config.WallClimb, Callback = function(value) Config.WallClimb = value end })
Tabs.Movement:AddSlider("ClimbSpeed", { Title = "Climb Speed", Default = Config.ClimbSpeed, Min = 10, Max = 150, Rounding = 0, Callback = function(value) Config.ClimbSpeed = value end })

Tabs.Survival:AddToggle("AntiAFK", { Title = "Anti AFK", Default = Config.AntiAFK, Callback = function(value) Config.AntiAFK = value end })

Tabs.Performance:AddSection("FPS Boost")
Tabs.Performance:AddToggle("FPSBoost", { Title = "FPS Boost (Partes Lisas)", Default = Config.FPSBoost, Callback = function(value) Config.FPSBoost = value; ApplyGraphics() end })
Tabs.Performance:AddToggle("Textures", { Title = "Remove Textures", Default = Config.RemoveTextures, Callback = function(value) Config.RemoveTextures = value; ApplyGraphics() end })
Tabs.Performance:AddToggle("Decals", { Title = "Remove Decals", Default = Config.RemoveDecals, Callback = function(value) Config.RemoveDecals = value; ApplyGraphics() end })
Tabs.Performance:AddToggle("Shadows", { Title = "Disable Shadows", Default = Config.DisableShadows, Callback = function(value) Config.DisableShadows = value; ApplyLighting() end })
Tabs.Performance:AddToggle("Particles", { Title = "Disable Particles", Default = Config.DisableParticles, Callback = function(value) Config.DisableParticles = value; ApplyGraphics() end })
Tabs.Performance:AddToggle("Fog", { Title = "Disable Fog", Default = Config.DisableFog, Callback = function(value) Config.DisableFog = value; ApplyLighting() end })
Tabs.Performance:AddToggle("FPSCounter", { Title = "FPS Counter", Default = Config.FPSCounter, Callback = function(value) Config.FPSCounter = value; CreateFPSCounter() end })

Tabs.Configurations:AddSection("Gerenciador de configurações")
Tabs.Configurations:AddParagraph({ Title = "Configurações salvas", Content = "Crie configurações diferentes com nomes personalizados." })
Tabs.Configurations:AddInput("ConfigNameInput", { Title = "Nome da configuração", Default = "", Placeholder = "Exemplo: MinhaConfig", Numeric = false, Finished = false, Callback = function(value) end })
Tabs.Configurations:AddDropdown("ConfigSelector", { Title = "Selecionar configuração", Values = GetConfigFiles(), Multi = false, Default = nil, Callback = function(value) SelectedConfig = value end })
ConfigDropdown = Fluent.Options.ConfigSelector

Tabs.Configurations:AddButton({ Title = "Salvar configuração", Callback = function() local option = Fluent.Options.ConfigNameInput; SaveNamedConfig(option and option.Value or "") end })
Tabs.Configurations:AddButton({ Title = "Carregar configuração selecionada", Callback = function() if not SelectedConfig then Notify("Configurações", "Selecione uma config primeiro.", 4); return end; LoadAndApply(SelectedConfig) end })
Tabs.Configurations:AddButton({ Title = "Excluir configuração selecionada", Callback = function() if not SelectedConfig then Notify("Configurações", "Selecione uma config primeiro.", 4); return end; DeleteNamedConfig(SelectedConfig) end })
Tabs.Configurations:AddButton({ Title = "Atualizar lista", Callback = function() local files = UpdateDropdown(); Notify("Configurações", tostring(#files) .. " config(s) encontrada(s).", 4) end })

Tabs.Configurations:AddSection("Configuração padrão")
Tabs.Configurations:AddButton({ Title = "Restaurar padrões", Callback = function() ResetTable(Config, Defaults); ApplyAllSettings() end })

--==================================================
-- CLEANUP & INIT
--==================================================
local function Cleanup()
    if not Running then return end
    Running = false

    Config.ESP_Players = false; Config.ESP_Monsters = false; Config.ESP_NPCs = false
    Config.Noclip = false; Config.WallClimb = false
    Config.Speed = false; Config.Jump = false; Config.SpamDash = false

    RemoveESP(); SetNoclip(false); RestoreMovement(); RestoreGraphics()

    Config.Fullbright = false; Config.DisableShadows = false; Config.DisableFog = false
    ApplyLighting()

    if Workspace.CurrentCamera then Workspace.CurrentCamera.FieldOfView = OriginalFOV end
    if DashGui then DashGui:Destroy() end
    if FPSGui then FPSGui:Destroy() end

    for _, connection in ipairs(Connections) do
        pcall(function() connection:Disconnect() end)
    end
    table.clear(Connections)

    pcall(function() Fluent:Destroy() end)
    Env.APE_VANGUARD_CLEANUP = nil
    print("[APE VANGUARD] Cleanup completed.")
end

Env.APE_VANGUARD_CLEANUP = Cleanup

ApplyLighting()
ApplyGraphics()
UpdateDropdown()
Window:SelectTab(1)

Notify("APE VANGUARD HUB", "V9.1 ESP EDITION carregado!", 6)
print("APE VANGUARD HUB V9.1 ESP EDITION LOADED")
