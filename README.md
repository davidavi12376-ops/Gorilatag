(Este script foi desenvolvido pelo k4 para jogos de gorilla tag este script n foi pensado para jogos universais de gorila tag mas pega em alguns)
se você está vendo esse read me você e muito besta pra pegar esse script modificar e coloca seus créditos por que é muito simples tenha vergonha na cara vc e um skid de bosta 


local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local UIS = game:GetService("UserInputService")
local VirtualUser = game:GetService("VirtualUser")

local Player = Players.LocalPlayer
local Camera = workspace.CurrentCamera

--limpar
if getgenv and getgenv().ApeVanguardCleanup then
    pcall(getgenv().ApeVanguardCleanup)
end

local Connections = {}
local Running = true

local function Connect(signal, callback)
    local connection = signal:Connect(callback)
    table.insert(Connections, connection)
    return connection
end

-- configuração 
local Config = {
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

-- características 
local Character
local Humanoid
local Root

local function UpdateCharacter(char)
    Character = char
    Humanoid = char:WaitForChild("Humanoid", 10)
    Root = char:WaitForChild("HumanoidRootPart", 10)
end

if Player.Character then
    task.spawn(UpdateCharacter, Player.Character)
end

Connect(Player.CharacterAdded, UpdateCharacter)

-- FLUENT
local Fluent = loadstring(game:HttpGet(
    "https://github.com/dawid-scripts/Fluent/releases/latest/download/main.lua"
))()

local Window = Fluent:CreateWindow({
    Title = "🦍 gorila tag ",
    SubTitle = "versao V6.01",
    TabWidth = 160,
    Size = UDim2.fromOffset(580, 500),
    Acrylic = false,
    Theme = "Dark",
    MinimizeKey = Enum.KeyCode.RightControl
})

local Tabs = {
    Visual = Window:AddTab({
        Title = "Visual & ESP",
        Icon = "eye"
    }),

    Player = Window:AddTab({
        Title = "Player",
        Icon = "user"
    }),

    Noclip = Window:AddTab({
        Title = "Noclip",
        Icon = "ghost"
    }),

    Climb = Window:AddTab({
        Title = "Wall Climb",
        Icon = "mountain"
    }),

    Survive = Window:AddTab({
        Title = "Sobrevivência",
        Icon = "shield"
    }),

    FPS = Window:AddTab({
        Title = "FPS Boost",
        Icon = "zap"
    }),

    Config = Window:AddTab({
        Title = "Configurações",
        Icon = "settings"
    })
}

-- valores
local OriginalLighting = {
    Ambient = Lighting.Ambient,
    Brightness = Lighting.Brightness,
    GlobalShadows = Lighting.GlobalShadows,
    FogEnd = Lighting.FogEnd
}

local OriginalFOV = Camera.FieldOfView

-funções de salvamento
local function SafeAdd(fn)
    local success, err = pcall(fn)

    if not success then
        warn("[gorila tag ] UI ERROR:", err)
    end
end

-- sistema de dash
local DashReady = true

local function DoDash()
    if not DashReady or not Root or not Humanoid then
        return
    end

    if Humanoid.Health <= 0 then
        return
    end

    DashReady = false

    local direction = Humanoid.MoveDirection

    if direction.Magnitude < 0.1 then
        direction = Root.CFrame.LookVector
    end

    local velocity = Instance.new("BodyVelocity")
    velocity.Name = "ApeDashVelocity"
    velocity.MaxForce = Vector3.new(100000, 0, 100000)
    velocity.Velocity = direction.Unit * Config.DashSpeed
    velocity.Parent = Root

    task.delay(0.2, function()
        if velocity then
            velocity:Destroy()
        end
    end)

    task.delay(Config.DashCooldown, function()
        DashReady = true
    end)
end

—Gui pra celular 

local DashGUI = Instance.new("ScreenGui")
DashGUI.Name = "ApeVanguardMobile"
DashGUI.ResetOnSpawn = false

pcall(function()
    DashGUI.Parent = game:GetService("CoreGui")
end)

if not DashGUI.Parent then
    DashGUI.Parent = Player:WaitForChild("PlayerGui")
end

local DashButton = Instance.new("TextButton")
DashButton.Name = "DashButton"
DashButton.Size = UDim2.fromOffset(75, 75)
DashButton.Position = UDim2.new(1, -95, 0.65, 0)
DashButton.AnchorPoint = Vector2.new(0, 0)
DashButton.BackgroundColor3 = Color3.fromRGB(100, 60, 180)
DashButton.Text = "DASH"
DashButton.TextColor3 = Color3.new(1, 1, 1)
DashButton.TextSize = 17
DashButton.Font = Enum.Font.GothamBold
DashButton.Parent = DashGUI

local Corner = Instance.new("UICorner")
Corner.CornerRadius = UDim.new(1, 0)
Corner.Parent = DashButton

DashButton.

--full bright 

local function SetFullbright(enabled)
    if enabled then
        Lighting.Ambient = Color3.new(1, 1, 1)
        Lighting.OutdoorAmbient = Color3.new(1, 1, 1)
        Lighting.Brightness = 3
        Lighting.GlobalShadows = false
        Lighting.FogEnd = 100000
    else
        Lighting.Ambient = OriginalLighting.Ambient
        Lighting.Brightness = OriginalLighting.Brightness
        Lighting.GlobalShadows = OriginalLighting.GlobalShadows
        Lighting.FogEnd = OriginalLighting.FogEnd
    end
end

-- esp

local ESPObjects = {}

local function RemoveESP()
    for model, highlight in pairs(ESPObjects) do
        if highlight then
            highlight:Destroy()
        end

        ESPObjects[model] = nil
    end
end

local function AddESP(model)
    if not Config.ESP then return end
    if model == Character then return end
    if not model:IsA("Model") then return end
    if Players:GetPlayerFromCharacter(model) then return end
    if not model:FindFirstChildOfClass("Humanoid") then return end
    if ESPObjects[model] then return end

    local highlight = Instance.new("Highlight")
    highlight.Name = "ApeESP"
    highlight.FillColor = Color3.fromRGB(255, 40, 40)
    highlight.OutlineColor = Color3.new(1, 1, 1)
    highlight.FillTransparency = 0.5
    highlight.Adornee = model
    highlight.Parent = model

    ESPObjects[model] = highlight
end

task.spawn(function()
    while Running do
        if Config.ESP then
            for _, object in ipairs(workspace:GetDescendants()) do
                if object:IsA("Model") then
                    AddESP(object)
                end
            end
        else
            RemoveESP()
        end

        task.wait(2)
    end
end)

-- colisões 

local OriginalCollision = {}

local function SetNoclip(enabled)
    Config.Noclip = enabled

    if not Character then return end

    if enabled then
        for _, part in ipairs(Character:GetDescendants()) do
            if part:IsA("BasePart") then
                if OriginalCollision[part] == nil then
                    OriginalCollision[part] = part.CanCollide
                end

                part.CanCollide = false
            end
        end
    else
        for part, original in pairs(OriginalCollision) do
            if part and part.Parent then
                part.CanCollide = original
            end

            OriginalCollision[part] = nil
        end
    end
end

-- fps boost

local OriginalProperties = {}

local function SaveProperty(object, property)
    if not OriginalProperties[object] then
        OriginalProperties[object] = {}
    end

    if OriginalProperties[object][property] == nil then
        local success, value = pcall(function()
            return object[property]
        end)

        if success then
            OriginalProperties[object][property] = value
        end
    end
end

local function ChangeProperty(object, property, value)
    SaveProperty(object, property)

    pcall(function()
        object[property] = value
    end)
end

local function OptimizeObject(object)
    if Config.RemoveTextures then
        if object:IsA("MeshPart") then
            ChangeProperty(object, "TextureID", "")
        elseif object:IsA("SpecialMesh") then
            ChangeProperty(object, "TextureId", "")
        end
    end

    if Config.RemoveDecals then
        if object:IsA("Decal") or object:IsA("Texture") then
            ChangeProperty(object, "Transparency", 1)
        end
    end

    if Config.DisableParticles then
        if object:IsA("ParticleEmitter")
        or object:IsA("Trail")
        or object:IsA("Beam") then
            ChangeProperty(object, "Enabled", false)
        end
    end

    if Config.FPSBoost and object:IsA("BasePart") then
        ChangeProperty(object, "Material", Enum.Material.SmoothPlastic)
        ChangeProperty(object, "Reflectance", 0)
    end
end

local function ApplyFPSBoost()
    for _, object in ipairs(workspace:GetDescendants()) do
        OptimizeObject(object)
    end

    if Config.DisableShadows then
        Lighting.GlobalShadows = false
    end

    if Config.DisableFog then
        Lighting.FogEnd = 100000
    end
end

local function RestoreGraphics()
    for object, properties in pairs(OriginalProperties) do
        if object and object.Parent then
            for property, value in pairs(properties) do
                pcall(function()
                    object[property] = value
                end)
            end
        end
    end

    table.clear(OriginalProperties)

    Lighting.GlobalShadows = OriginalLighting.GlobalShadows
    Lighting.FogEnd = OriginalLighting.FogEnd
end

-- ant afk 

Connect(Player.Idled, function()
    if Config.AntiAFK then
        pcall(function()
            VirtualUser:CaptureController()
            VirtualUser:ClickButton2(Vector2.new())
        end)
    end
end)

-- input

Connect(UIS.InputBegan, function(input, processed)
    if processed then return end

    if input.KeyCode == Enum.KeyCode.Q then
        DoDash()
    elseif input.KeyCode == Enum.KeyCode.N then
        SetNoclip(not Config.Noclip)
    elseif input.KeyCode == Enum.KeyCode.E then
        Config.ESP = not Config.ESP
    end
end)

-- menu de movimentos

Connect(RunService.Heartbeat, function()
    if not Running then return end
    if not Character or not Humanoid or not Root then return end
    if Humanoid.Health <= 0 then return end

    -- NOCLIP
    if Config.Noclip then
        for _, part in ipairs(Character:GetDescendants()) do
            if part:IsA("BasePart") then
                if OriginalCollision[part] == nil then
                    OriginalCollision[part] = part.CanCollide
                end

                part.CanCollide = false
            end
        end
    end

    -- SPEED
    if Config.Speed then
        Humanoid.WalkSpeed = Config.SpeedValue
    end

    -- JUMP
    if Config.Jump then
        Humanoid.UseJumpPower = true
        Humanoid.JumpPower = Config.JumpValue
    end

    -- AIR SPEED
    if Config.AirSpeed and Humanoid.FloorMaterial == Enum.Material.Air then
        local velocity = Root.AssemblyLinearVelocity
        local direction = Humanoid.MoveDirection

        if direction.Magnitude > 0.05 then
            Root.AssemblyLinearVelocity = Vector3.new(
                direction.X * Config.AirSpeedValue,
                velocity.Y,
                direction.Z * Config.AirSpeedValue
            )
        end
    end

    -- WALL CLIMB
    if Config.WallClimb then
        local direction = Root.CFrame.LookVector

        local params = RaycastParams.new()
        params.FilterType = Enum.RaycastFilterType.Exclude
        params.FilterDescendantsInstances = {Character}

        local result = workspace:Raycast(
            Root.Position,
            direction * 3,
            params
        )

        if result then
            local velocity = Root.AssemblyLinearVelocity

            Root.AssemblyLinearVelocity = Vector3.new(
                velocity.X,
                Config.ClimbSpeed,
                velocity.Z
            )
        end
    end
end)

-- FOV

Connect(RunService.RenderStepped, function()
    if Config.ForceFOV and Camera then
        Camera.FieldOfView = Config.FOV
    end
end)


-- visual do menu 

SafeAdd(function()
    Tabs.Visual:AddToggle("ESP", {
        Title = "ESP de Monstros",
        Default = false
    }):OnChanged(function(v)
        Config.ESP = v
    end)
end)

SafeAdd(function()
    Tabs.Visual:AddToggle("Fullbright", {
        Title = "Fullbright",
        Default = false
    }):OnChanged(SetFullbright)
end)

SafeAdd(function()
    Tabs.Visual:AddToggle("FOV", {
        Title = "Forçar FOV",
        Default = false
    }):OnChanged(function(v)
        Config.ForceFOV = v
    end)
end)

SafeAdd(function()
    Tabs.Visual:AddSlider("FOVValue", {
        Title = "Campo de visão",
        Default = 100,
        Min = 30,
        Max = 120,
        Rounding = 0
    }):OnChanged(function(v)
        Config.FOV = v
    end)
end)

-- menu local

SafeAdd(function()
    Tabs.Player:AddToggle("Speed", {
        Title = "Speed",
        Default = false
    }):OnChanged(function(v)
        Config.Speed = v
    end)
end)

SafeAdd(function()
    Tabs.Player:AddSlider("SpeedValue", {
        Title = "Velocidade",
        Default = 60,
        Min = 16,
        Max = 150
    }):OnChanged(function(v)
        Config.SpeedValue = v
    end)
end)

SafeAdd(function()
    Tabs.Player:AddToggle("Jump", {
        Title = "Jump Boost",
        Default = false
    }):OnChanged(function(v)
        Config.Jump = v
    end)
end)

SafeAdd(function()
    Tabs.Player:AddSlider("JumpValue", {
        Title = "Força do pulo",
        Default = 100,
        Min = 25,
        Max = 200
    }):OnChanged(function(v)
        Config.JumpValue = v
    end)
end)

SafeAdd(function()
    Tabs.Player:AddToggle("AirSpeed", {
        Title = "Air Speed",
        Default = false
    }):OnChanged(function(v)
        Config.AirSpeed = v
    end)
end)

SafeAdd(function()
    Tabs.Player:AddSlider("AirSpeedValue", {
        Title = "Velocidade no ar",
        Default = 60,
        Min = 16,
        Max = 150
    }):OnChanged(function(v)
        Config.AirSpeedValue = v
    end)
end)

SafeAdd(function()
    Tabs.Player:AddToggle("AirControl", {
        Title = "Air Control",
        Default = true
    }):OnChanged(function(v)
        Config.AirControl = v
    end)
end)

SafeAdd(function()
    Tabs.Player:AddButton({
        Title = "Executar Dash",
        Callback = DoDash
    })
end)

SafeAdd(function()
    Tabs.Player:AddSlider("DashSpeed", {
        Title = "Força do Dash",
        Default = 150,
        Min = 50,
        Max = 300
    }):OnChanged(function(v)
        Config.DashSpeed = v
    end)
end)

-- menu do noclip

SafeAdd(function()
    Tabs.Noclip:AddToggle("Noclip", {
        Title = "Ativar Noclip",
        Default = false
    }):OnChanged(SetNoclip)
end)

SafeAdd(function()
    Tabs.Noclip:AddParagraph({
        Title = "Noclip",
        Content = "Gerencia as colisões locais do personagem."
    })
end)

-- menu do wallclimb

SafeAdd(function()
    Tabs.Climb:AddToggle("WallClimb", {
        Title = "Ativar Wall Climb",
        Default = false
    }):OnChanged(function(v)
        Config.WallClimb = v
    end)
end)

SafeAdd(function()
    Tabs.Climb:AddSlider("ClimbSpeed", {
        Title = "Velocidade de escalada",
        Default = 35,
        Min = 5,
        Max = 100
    }):OnChanged(function(v)
        Config.ClimbSpeed = v
    end)
end)

-- menu sobrevivência 

SafeAdd(function()
    Tabs.Survive:AddToggle("AntiAFK", {
        Title = "Anti AFK",
        Default = true
    }):OnChanged(function(v)
        Config.AntiAFK = v
    end)
end)

SafeAdd(function()
    Tabs.Survive:AddParagraph({
        Title = "Monitoramento",
        Content = "Recursos de sobrevivência dependem da implementação do servidor."
    })
end)

-- menu de fps boost 

SafeAdd(function()
    Tabs.FPS:AddToggle("FPSBoost", {
        Title = "Low Graphics",
        Default = false
    }):OnChanged(function(v)
        Config.FPSBoost = v

        if v then
            ApplyFPSBoost()
        else
            RestoreGraphics()
        end
    end)
end)

SafeAdd(function()
    Tabs.FPS:AddToggle("Textures", {
        Title = "Remove Textures",
        Default = false
    }):OnChanged(function(v)
        Config.RemoveTextures = v
        ApplyFPSBoost()
    end)
end)

SafeAdd(function()
    Tabs.FPS:AddToggle("Decals", {
        Title = "Remove Decals",
        Default = false
    }):OnChanged(function(v)
        Config.RemoveDecals = v
        ApplyFPSBoost()
    end)
end)

SafeAdd(function()
    Tabs.FPS:AddToggle("Shadows", {
        Title = "Disable Shadows",
        Default = false
    }):OnChanged(function(v)
        Config.DisableShadows = v

        Lighting.GlobalShadows = not v
    end)
end)

SafeAdd(function()
    Tabs.FPS:AddToggle("Particles", {
        Title = "Disable Particles",
        Default = false
    }):OnChanged(function(v)
        Config.DisableParticles = v
        ApplyFPSBoost()
    end)
end)

SafeAdd(function()
    Tabs.FPS:AddToggle("Fog", {
        Title = "Disable Fog",
        Default = false
    }):OnChanged(function(v)
        Config.DisableFog = v

        if v then
            Lighting.FogEnd = 100000
        else
            Lighting.FogEnd = OriginalLighting.FogEnd
        end
    end)
end)

SafeAdd(function()
    Tabs.FPS:AddButton({
        Title = "Potato Mode",
        Callback = function()
            Config.FPSBoost = true
            Config.RemoveTextures = true
            Config.RemoveDecals = true
            Config.DisableShadows = true
            Config.DisableParticles = true
            Config.DisableFog = true

            ApplyFPSBoost()
        end
    })
end)

SafeAdd(function()
    Tabs.FPS:AddButton({
        Title = "Restaurar gráficos",
        Callback = function()
            Config.FPSBoost = false
            Config.RemoveTextures = false
            Config.RemoveDecals = false
            Config.DisableShadows = false
            Config.DisableParticles = false
            Config.DisableFog = false

            RestoreGraphics()
        end
    })
end)

-- configuração 

SafeAdd(function()
    Tabs.Config:AddButton({
        Title = "Restaurar personagem",
        Callback = function()
            SetNoclip(false)

            Config.Speed = false
            Config.Jump = false
            Config.AirSpeed = false
            Config.WallClimb = false
        end
    })
end)

SafeAdd(function()
    Tabs.Config:AddButton({
        Title = "Fechar Hub",
        Callback = function()
            Running = false

            SetNoclip(false)
            RemoveESP()
            RestoreGraphics()
            SetFullbright(false)

            for _, connection in ipairs(Connections) do
                pcall(function()
                    connection:Disconnect()
                end)
            end

            DashGUI:Destroy()
            Fluent:Destroy()
        end
    })
end)

-- limpar registro

if getgenv then
    getgenv().ApeVanguardCleanup = function()
        Running = false

        SetNoclip(false)
        RemoveESP()
        RestoreGraphics()

        for _, connection in ipairs(Connections) do
            pcall(function()
                connection:Disconnect()
            end)
        end

        pcall(function()
            DashGUI:Destroy()
            Fluent:Destroy()
        end)
    end
end

Fluent:Notify({
    Title = "gorila tag ",
    Content = "Hub carregado! Obrigado por usar.",
    Duration = 5
})

Window:SelectTab(1)
