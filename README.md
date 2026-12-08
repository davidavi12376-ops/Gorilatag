repeat task.wait() until game:IsLoaded()

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local UserInputService = game:GetService("UserInputService")
local VirtualUser = game:GetService("VirtualUser")
local HttpService = game:GetService("HttpService")
local Workspace = game:GetService("Workspace")

local LocalPlayer = Players.LocalPlayer
local Env = getgenv and getgenv() or _G

if Env.APE_VANGUARD_CLEANUP then pcall(Env.APE_VANGUARD_CLEANUP) end

local Running = true
local Connections = {}
local OriginalCollision = {}
local OriginalGraphics = {}
local OriginalMovement = {}
local SpeedWatcherConnection
local PlayerCharacters = {}

--==================================================
-- CONFIG
--==================================================
local Defaults = {
    -- Movimento
    Speed = false, SpeedValue = 60, Jump = false, JumpValue = 100,
    AirSpeed = false, AirSpeedValue = 60, AirControl = true,
    Noclip = false, WallClimb = false, ClimbSpeed = 35,
    DashSpeed = 150, DashCooldown = 0.5, SpamDash = false,
    -- Anti-tunnel / auto-unstuck
    AntiTunnel = true, AutoUnstuck = true,
    -- Visual
    Fullbright = false, ForceFOV = false, FOV = 100,
    RemoveBlindness = true, -- NOVO: Removedor de tela preta automático
    -- ESP
    ESP = false,
    ESPShowPlayers = true, ESPShowNPCs = true,
    ESPBox = true, ESPCornerBox = false, ESPName = true,
    ESPDistance = true, ESPHealth = true, ESPSkeleton = false,
    ESPTracer = false, ESPHighlight = true, ESPMaxDistance = 800,
    -- Sobrevivência
    AntiAFK = true,
    -- Performance
    FPSBoost = false, RemoveTextures = false, RemoveDecals = false,
    DisableShadows = false, DisableParticles = false, DisableFog = false,
    FPSCounter = false
}
local Config = table.clone(Defaults)

local function ResetTable(target, source)
    table.clear(target)
    for k, v in pairs(source) do target[k] = v end
end

--==================================================
-- NOTIFICAÇÕES & FLUENT
--==================================================
local Fluent
local function Notify(title, content, duration)
    if Fluent then pcall(function()
        Fluent:Notify({ Title = title, Content = content, Duration = duration or 4 })
    end) end
end

local ok, result = pcall(function()
    return loadstring(game:HttpGet("https://github.com/dawid-scripts/Fluent/releases/latest/download/main.lua"))()
end)
if not ok or not result then warn("[APE VANGUARD] Fluent falhou."); return end
Fluent = result

local Window = Fluent:CreateWindow({
    Title = "APE VANGUARD HUB", SubTitle = "V9.4 BLINDNESS REMOVER",
    TabWidth = 160, Size = UDim2.fromOffset(580, 460),
    Acrylic = false, Theme = "Dark", MinimizeKey = Enum.KeyCode.RightControl
})

local Tabs = {
    Visual = Window:AddTab({ Title = "Visual & ESP", Icon = "eye" }),
    Player = Window:AddTab({ Title = "Player", Icon = "user" }),
    Movement = Window:AddTab({ Title = "Movement", Icon = "zap" }),
    Survival = Window:AddTab({ Title = "Sobrevivência", Icon = "shield" }),
    Performance = Window:AddTab({ Title = "Performance", Icon = "gauge" }),
    Configurations = Window:AddTab({ Title = "Configurações", Icon = "settings" })
}

--==================================================
-- SISTEMA ANTI-BLINDNESS (REMOVEDOR DE TELA PRETA)
--==================================================
local function IsBlackColor(c)
    return c.R < 0.15 and c.G < 0.15 and c.B < 0.15
end

local function CheckAndDestroyBlind(gui)
    if not Config.RemoveBlindness then return end
    
    -- 1. Checa por nomes suspeitos na ScreenGui inteira
    local lowerName = gui.Name:lower()
    if lowerName:find("blind") or lowerName:find("dark") or lowerName:find("black") or lowerName:find("vignette") then
        gui:Destroy()
        return
    end

    -- 2. Checa elementos dentro da GUI (Frames pretos gigantes ou Imagens pretas)
    for _, obj in ipairs(gui:GetDescendants()) do
        if obj:IsA("Frame") or obj:IsA("ImageLabel") or obj:IsA("TextLabel") then
            local sizeX = obj.AbsoluteSize.X
            local sizeY = obj.AbsoluteSize.Y
            local isBlack = (obj:IsA("Frame") and IsBlackColor(obj.BackgroundColor3)) or 
                            (obj:IsA("ImageLabel") and obj.ImageColor3 == Color3.new(0,0,0))
            
            -- Se for preto e cobrir quase a tela toda (ex: > 400x400 em mobile ou PC)
            if isBlack and sizeX > 300 and sizeY > 300 then
                obj.Visible = false
                obj.BackgroundTransparency = 1
                if obj:IsA("ImageLabel") then obj.ImageTransparency = 1 end
            end
        end
    end
end

local function ClearAllBlindness()
    if not LocalPlayer:FindFirstChild("PlayerGui") then return end
    for _, gui in ipairs(LocalPlayer.PlayerGui:GetChildren()) do
        CheckAndDestroyBlind(gui)
    end
end

-- Monitoramento automático: se uma nova GUI de cegueira for criada, destrói na hora
table.insert(Connections, LocalPlayer:WaitForChild("PlayerGui").ChildAdded:Connect(function(child)
    task.wait(0.2) -- Pequeno delay para o jogo terminar de configurar as propriedades
    CheckAndDestroyBlind(child)
end))

-- Tecla de atalho (B) para limpar a tela manualmente se der algum bug
table.insert(Connections, UserInputService.InputBegan:Connect(function(input, processed)
    if processed or not Running then return end
    if input.KeyCode == Enum.KeyCode.B then
        ClearAllBlindness()
        Notify("Anti-Blindness", "Tela limpa manualmente.", 3)
    end
end))

--==================================================
-- CACHE PLAYER CHARACTERS
--==================================================
local function RebuildPlayerCharacters()
    table.clear(PlayerCharacters)
    for _, p in ipairs(Players:GetPlayers()) do
        if p.Character then PlayerCharacters[p.Character] = true end
    end
end
RebuildPlayerCharacters()

table.insert(Connections, Players.PlayerAdded:Connect(function(p)
    table.insert(Connections, p.CharacterAdded:Connect(function(c) PlayerCharacters[c] = true end))
end))
table.insert(Connections, Players.PlayerRemoving:Connect(function()
    task.defer(RebuildPlayerCharacters)
end))

--==================================================
-- CHARACTER SYSTEM
--==================================================
local Character, Humanoid, RootPart

local function GetCharacter()
    Character = LocalPlayer.Character
    if not Character then return false end
    Humanoid = Character:FindFirstChildOfClass("Humanoid")
    RootPart = Character:FindFirstChild("HumanoidRootPart")
    return Humanoid ~= nil and RootPart ~= nil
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
    local hum = char:WaitForChild("Humanoid", 5)
    if not hum then return end
    Humanoid = hum
    RootPart = char:WaitForChild("HumanoidRootPart", 5)

    OriginalMovement = {
        WalkSpeed = hum.WalkSpeed, JumpPower = hum.JumpPower,
        JumpHeight = hum.JumpHeight, UseJumpPower = hum.UseJumpPower
    }

    if SpeedWatcherConnection then SpeedWatcherConnection:Disconnect() end
    SpeedWatcherConnection = hum:GetPropertyChangedSignal("WalkSpeed"):Connect(function()
        if Config.Speed and Running and hum.Parent and hum.WalkSpeed ~= Config.SpeedValue then
            hum.WalkSpeed = Config.SpeedValue
        end
    end)

    if Config.Noclip then table.clear(OriginalCollision) end
end

table.insert(Connections, LocalPlayer.CharacterAdded:Connect(OnCharacterAdded))
if LocalPlayer.Character then OnCharacterAdded(LocalPlayer.Character) end

--==================================================
-- ANTI-TUNNEL
--==================================================
local AntiTunnelParams = RaycastParams.new()
AntiTunnelParams.FilterType = Enum.RaycastFilterType.Exclude
AntiTunnelParams.IgnoreWater = true

local SAFE_FRAMETIME = 1 / 30
local WALL_MARGIN = 3

local function GetSafeVelocity(direction, desiredSpeed, currentVel)
    if not GetCharacter() then return currentVel end
    if desiredSpeed < 60 then
        return Vector3.new(direction.X * desiredSpeed, currentVel.Y, direction.Z * desiredSpeed)
    end
    AntiTunnelParams.FilterDescendantsInstances = {Character}
    local lookDist = desiredSpeed * SAFE_FRAMETIME + WALL_MARGIN
    local hit = Workspace:Raycast(RootPart.Position, direction.Unit * lookDist, AntiTunnelParams)
    if hit then
        local safeDist = math.max(hit.Distance - WALL_MARGIN, 1)
        local safeSpeed = math.clamp(safeDist / SAFE_FRAMETIME, 16, desiredSpeed)
        return Vector3.new(direction.X * safeSpeed, currentVel.Y, direction.Z * safeSpeed)
    end
    return Vector3.new(direction.X * desiredSpeed, currentVel.Y, direction.Z * desiredSpeed)
end

--==================================================
-- AUTO-UNSTUCK
--==================================================
local LastUnstuck = 0
local function CheckUnstuck()
    if not Config.AutoUnstuck or not GetCharacter() then return end
    if os.clock() - LastUnstuck < 0.6 then return end
    local pos = RootPart.Position
    AntiTunnelParams.FilterDescendantsInstances = {Character}
    local dirs = {
        Vector3.new(0,1,0), Vector3.new(0,-1,0),
        Vector3.new(1,0,0), Vector3.new(-1,0,0),
        Vector3.new(0,0,1), Vector3.new(0,0,-1)
    }
    local allBlocked = true
    for _, d in ipairs(dirs) do
        if not Workspace:Raycast(pos, d * 4, AntiTunnelParams) then allBlocked = false; break end
    end
    if allBlocked then
        LastUnstuck = os.clock()
        local checkTop = Workspace:Raycast(pos, Vector3.new(0,30,0), AntiTunnelParams)
        if checkTop then
            local safePos = checkTop.Position + Vector3.new(0,5,0)
            RootPart.CFrame = CFrame.new(safePos) * (RootPart.CFrame - RootPart.Position)
            Notify("Auto-Unstuck", "Liberado de parede.", 3)
        end
    end
end

--==================================================
-- ESP SYSTEM (COMPLETO)
--==================================================
local DrawingLib = Drawing or (getgenv and getgenv().Drawing)
local HasDrawing = false
if DrawingLib then
    HasDrawing = pcall(function() local t = DrawingLib.new("Line"); t:Remove() end)
end

local ESPEntries = {}

local SKELETON_R15 = {
    {"Head","UpperTorso"},{"UpperTorso","LowerTorso"},
    {"UpperTorso","LeftUpperArm"},{"LeftUpperArm","LeftLowerArm"},{"LeftLowerArm","LeftHand"},
    {"UpperTorso","RightUpperArm"},{"RightUpperArm","RightLowerArm"},{"RightLowerArm","RightHand"},
    {"LowerTorso","LeftUpperLeg"},{"LeftUpperLeg","LeftLowerLeg"},{"LeftLowerLeg","LeftFoot"},
    {"LowerTorso","RightUpperLeg"},{"RightUpperLeg","RightLowerLeg"},{"RightLowerLeg","RightFoot"},
}
local SKELETON_R6 = {
    {"Head","Torso"},{"Torso","Left Arm"},{"Torso","Right Arm"},
    {"Torso","Left Leg"},{"Torso","Right Leg"},
}

local function CreateDrawing(class, props)
    if not HasDrawing then return nil end
    local okd, d = pcall(function() return DrawingLib.new(class) end)
    if not okd or not d then return nil end
    for k, v in pairs(props) do pcall(function() d[k] = v end) end
    return d
end

local function DestroyEntry(entry)
    if not entry then return end
    if entry.Highlight then pcall(function() entry.Highlight:Destroy() end) end
    if entry.Box then pcall(function() entry.Box:Remove() end) end
    if entry.CornerLines then
        for _, l in ipairs(entry.CornerLines) do pcall(function() l:Remove() end) end
    end
    if entry.NameText then pcall(function() entry.NameText:Remove() end) end
    if entry.DistText then pcall(function() entry.DistText:Remove() end) end
    if entry.HealthBg then pcall(function() entry.HealthBg:Remove() end) end
    if entry.HealthFill then pcall(function() entry.HealthFill:Remove() end) end
    if entry.Tracer then pcall(function() entry.Tracer:Remove() end) end
    if entry.Skeleton then
        for _, sk in ipairs(entry.Skeleton) do
            if sk.line then pcall(function() sk.line:Remove() end) end
        end
    end
end

local function CreateEntry(model, isPlayer)
    local col = isPlayer and Color3.fromRGB(80,180,255) or Color3.fromRGB(255,80,80)
    local entry = { model = model, isPlayer = isPlayer }

    if Config.ESPHighlight then
        local hl = Instance.new("Highlight")
        hl.Name = "APE_ESP"
        hl.FillColor = col
        hl.OutlineColor = Color3.fromRGB(255,255,255)
        hl.FillTransparency = 0.6
        hl.OutlineTransparency = 0
        hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
        hl.Adornee = model
        hl.Parent = model
        entry.Highlight = hl
    end

    if HasDrawing then
        if Config.ESPBox then
            entry.Box = CreateDrawing("Rectangle", { Thickness = 1, Filled = false, Color = col, Transparency = 1, Visible = false })
        end
        if Config.ESPCornerBox then
            entry.CornerLines = {}
            for _ = 1, 8 do
                table.insert(entry.CornerLines, CreateDrawing("Line", { Thickness = 2, Color = col, Transparency = 1, Visible = false }))
            end
        end
        if Config.ESPName then
            entry.NameText = CreateDrawing("Text", { Size = 14, Center = true, Outline = true, Color = Color3.fromRGB(255,255,255), Visible = false })
        end
        if Config.ESPDistance then
            entry.DistText = CreateDrawing("Text", { Size = 13, Center = true, Outline = true, Color = Color3.fromRGB(220,220,220), Visible = false })
        end
        if Config.ESPHealth then
            entry.HealthBg = CreateDrawing("Rectangle", { Filled = true, Color = Color3.fromRGB(0,0,0), Transparency = 0.5, Visible = false })
            entry.HealthFill = CreateDrawing("Rectangle", { Filled = true, Color = Color3.fromRGB(80,255,100), Transparency = 1, Visible = false })
        end
        if Config.ESPTracer then
            entry.Tracer = CreateDrawing("Line", { Thickness = 1, Color = col, Transparency = 1, Visible = false })
        end
        if Config.ESPSkeleton then
            entry.Skeleton = {}
            local list = model:FindFirstChild("UpperTorso") and SKELETON_R15 or SKELETON_R6
            for _, conn in ipairs(list) do
                local line = CreateDrawing("Line", { Thickness = 1, Color = Color3.fromRGB(255,255,255), Transparency = 1, Visible = false })
                if line then
                    table.insert(entry.Skeleton, { from = conn[1], to = conn[2], line = line })
                end
            end
        end
    end

    return entry
end

local function GetBoxBounds(model)
    local cam = Workspace.CurrentCamera
    if not cam then return nil end
    local okb, cf, size = pcall(function()
        local c, s = model:GetBoundingBox(); return c, s
    end)
    if not okb or not cf then return nil end

    local minX, minY, maxX, maxY = math.huge, math.huge, -math.huge, -math.huge
    local anyOn = false
    for x = -0.5, 0.5, 1 do
        for y = -0.5, 0.5, 1 do
            for z = -0.5, 0.5, 1 do
                local wp = (cf * CFrame.new(size.X * x, size.Y * y, size.Z * z)).Position
                local sp, on = cam:WorldToViewportPoint(wp)
                if on and sp.Z > 0 then
                    anyOn = true
                    if sp.X < minX then minX = sp.X end
                    if sp.Y < minY then minY = sp.Y end
                    if sp.X > maxX then maxX = sp.X end
                    if sp.Y > maxY then maxY = sp.Y end
                end
            end
        end
    end
    if not anyOn then return nil end
    return minX, minY, maxX, maxY
end

local function UpdateEntry(entry)
    local model = entry.model
    if not model or not model.Parent then return false end
    local hum = model:FindFirstChildOfClass("Humanoid")
    if not hum or hum.Health <= 0 then return false end

    local cam = Workspace.CurrentCamera
    if not cam then return false end
    local root = model:FindFirstChild("HumanoidRootPart") or model:FindFirstChild("Torso") or model:FindFirstChild("UpperTorso")
    if not root then return false end

    local dist = (cam.CFrame.Position - root.Position).Magnitude

    if dist > Config.ESPMaxDistance then
        if entry.Box then entry.Box.Visible = false end
        if entry.CornerLines then for _, l in ipairs(entry.CornerLines) do l.Visible = false end end
        if entry.NameText then entry.NameText.Visible = false end
        if entry.DistText then entry.DistText.Visible = false end
        if entry.HealthBg then entry.HealthBg.Visible = false end
        if entry.HealthFill then entry.HealthFill.Visible = false end
        if entry.Tracer then entry.Tracer.Visible = false end
        if entry.Skeleton then for _, sk in ipairs(entry.Skeleton) do sk.line.Visible = false end end
        if entry.Highlight then entry.Highlight.Enabled = false end
        return true
    end
    if entry.Highlight then entry.Highlight.Enabled = true end

    local bx, by, ex, ey = GetBoxBounds(model)
    if bx then
        local w, h = ex - bx, ey - by
        if entry.Box then
            entry.Box.Position = Vector2.new(bx, by)
            entry.Box.Size = Vector2.new(w, h)
            entry.Box.Visible = true
        end
        if entry.CornerLines and #entry.CornerLines >= 8 then
            local cs = math.min(w, h) * 0.2
            local c = entry.CornerLines
            c[1].From = Vector2.new(bx, by); c[1].To = Vector2.new(bx + cs, by)
            c[2].From = Vector2.new(bx, by); c[2].To = Vector2.new(bx, by + cs)
            c[3].From = Vector2.new(ex, by); c[3].To = Vector2.new(ex - cs, by)
            c[4].From = Vector2.new(ex, by); c[4].To = Vector2.new(ex, by + cs)
            c[5].From = Vector2.new(bx, ey); c[5].To = Vector2.new(bx + cs, ey)
            c[6].From = Vector2.new(bx, ey); c[6].To = Vector2.new(bx, ey - cs)
            c[7].From = Vector2.new(ex, ey); c[7].To = Vector2.new(ex - cs, ey)
            c[8].From = Vector2.new(ex, ey); c[8].To = Vector2.new(ex, ey - cs)
            for _, l in ipairs(c) do l.Visible = true end
        end
        if entry.NameText then
            entry.NameText.Text = model.Name
            entry.NameText.Position = Vector2.new(bx + w/2, by - 16)
            entry.NameText.Visible = true
        end
        if entry.DistText then
            entry.DistText.Text = string.format("[%d]", math.floor(dist))
            entry.DistText.Position = Vector2.new(bx + w/2, ey + 4)
            entry.DistText.Visible = true
        end
        if entry.HealthBg and entry.HealthFill then
            local hp = math.clamp(hum.Health / math.max(hum.MaxHealth, 1), 0, 1)
            local barX, barY, barW = bx - 6, by, 3
            entry.HealthBg.Position = Vector2.new(barX, barY)
            entry.HealthBg.Size = Vector2.new(barW, h)
            entry.HealthBg.Visible = true
            entry.HealthFill.Position = Vector2.new(barX, barY + h * (1 - hp))
            entry.HealthFill.Size = Vector2.new(barW, h * hp)
            entry.HealthFill.Color = Color3.fromRGB(255 - 175 * hp, 255 * hp, 100)
            entry.HealthFill.Visible = true
        end
    else
        if entry.Box then entry.Box.Visible = false end
        if entry.CornerLines then for _, l in ipairs(entry.CornerLines) do l.Visible = false end end
        if entry.NameText then entry.NameText.Visible = false end
        if entry.DistText then entry.DistText.Visible = false end
        if entry.HealthBg then entry.HealthBg.Visible = false end
        if entry.HealthFill then entry.HealthFill.Visible = false end
    end

    if entry.Skeleton then
        for _, sk in ipairs(entry.Skeleton) do
            local fp = model:FindFirstChild(sk.from)
            local tp = model:FindFirstChild(sk.to)
            if fp and tp then
                local fs, fon = cam:WorldToViewportPoint(fp.Position)
                local ts, ton = cam:WorldToViewportPoint(tp.Position)
                if fon and ton and fs.Z > 0 and ts.Z > 0 then
                    sk.line.From = Vector2.new(fs.X, fs.Y)
                    sk.line.To = Vector2.new(ts.X, ts.Y)
                    sk.line.Visible = true
                else
                    sk.line.Visible = false
                end
            else
                sk.line.Visible = false
            end
        end
    end

    if entry.Tracer then
        local head = model:FindFirstChild("Head")
        if head then
            local sp, on = cam:WorldToViewportPoint(head.Position)
            if on and sp.Z > 0 then
                local vp = cam.ViewportSize
                entry.Tracer.From = Vector2.new(vp.X / 2, vp.Y)
                entry.Tracer.To = Vector2.new(sp.X, sp.Y)
                entry.Tracer.Visible = true
            else
                entry.Tracer.Visible = false
            end
        else
            entry.Tracer.Visible = false
        end
    end

    return true
end

local function AddESPModel(model)
    if not Config.ESP then return end
    if not model:IsA("Model") then return end
    if ESPEntries[model] then return end
    if model == LocalPlayer.Character then return end
    local hum = model:FindFirstChildOfClass("Humanoid")
    if not hum then return end
    if PlayerCharacters[model] then
        if not Config.ESPShowPlayers then return end
        if model == LocalPlayer.Character then return end
    else
        if not Config.ESPShowNPCs then return end
    end
    local entry = CreateEntry(model, PlayerCharacters[model] == true)
    ESPEntries[model] = entry

    table.insert(Connections, model.AncestryChanged:Connect(function(_, parent)
        if not parent then
            DestroyEntry(ESPEntries[model])
            ESPEntries[model] = nil
        end
    end))
end

local function RemoveAllESP()
    for m, e in pairs(ESPEntries) do DestroyEntry(e) end
    table.clear(ESPEntries)
end

local function RefreshESP()
    if not Config.ESP then RemoveAllESP(); return end
    local descs = Workspace:GetDescendants()
    for i, obj in ipairs(descs) do
        if obj:IsA("Model") and obj:FindFirstChildOfClass("Humanoid") then
            AddESPModel(obj)
        end
        if i % 500 == 0 then task.wait() end
    end
end

table.insert(Connections, Workspace.DescendantAdded:Connect(function(d)
    if not Config.ESP then return end
    if d:IsA("Model") then AddESPModel(d)
    elseif d:IsA("Humanoid") and d.Parent and d.Parent:IsA("Model") then AddESPModel(d.Parent) end
end))

table.insert(Connections, RunService.RenderStepped:Connect(function()
    if not Running or not Config.ESP then return end
    for model, entry in pairs(ESPEntries) do
        if not UpdateEntry(entry) then
            DestroyEntry(entry)
            ESPEntries[model] = nil
        end
    end
end))

--==================================================
-- LIGHTING
--==================================================
local OriginalLighting = {
    Ambient = Lighting.Ambient, OutdoorAmbient = Lighting.OutdoorAmbient,
    Brightness = Lighting.Brightness, GlobalShadows = Lighting.GlobalShadows,
    FogEnd = Lighting.FogEnd, ShadowSoftness = Lighting.ShadowSoftness
}

local function ApplyLighting()
    if Config.Fullbright then
        Lighting.Ambient = Color3.new(1,1,1)
        Lighting.OutdoorAmbient = Color3.new(1,1,1)
        Lighting.Brightness = 3
    else
        Lighting.Ambient = OriginalLighting.Ambient
        Lighting.OutdoorAmbient = OriginalLighting.OutdoorAmbient
        Lighting.Brightness = OriginalLighting.Brightness
    end
    Lighting.GlobalShadows = (Config.Fullbright or Config.DisableShadows) and false or OriginalLighting.GlobalShadows
    Lighting.ShadowSoftness = (Config.Fullbright or Config.DisableShadows) and 0 or OriginalLighting.ShadowSoftness
    Lighting.FogEnd = (Config.Fullbright or Config.DisableFog) and 100000 or OriginalLighting.FogEnd
end

--==================================================
-- NOCLIP
--==================================================
local function SetNoclip(enabled)
    Config.Noclip = enabled
    if not enabled then
        for part, orig in pairs(OriginalCollision) do
            if part and part.Parent then pcall(function() part.CanCollide = orig end) end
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
        end
    end
end

--==================================================
-- GRAPHICS
--==================================================
local function SaveProperty(obj, prop)
    if not OriginalGraphics[obj] then OriginalGraphics[obj] = {} end
    if OriginalGraphics[obj][prop] == nil then
        local okg, val = pcall(function() return obj[prop] end)
        if okg then OriginalGraphics[obj][prop] = val end
    end
end

local function RestoreGraphics()
    for obj, props in pairs(OriginalGraphics) do
        if obj and obj.Parent then
            for prop, val in pairs(props) do pcall(function() obj[prop] = val end) end
        end
    end
    table.clear(OriginalGraphics)
end

local function ApplyGraphicsToObject(obj)
    if Character and obj:IsDescendantOf(Character) then return end
    if Config.FPSBoost and obj:IsA("BasePart") then
        SaveProperty(obj, "Material"); SaveProperty(obj, "Reflectance")
        obj.Material = Enum.Material.SmoothPlastic; obj.Reflectance = 0
    end
    if Config.RemoveTextures and (obj:IsA("Texture") or obj:IsA("Decal")) then
        SaveProperty(obj, "Transparency"); obj.Transparency = 1
    end
    if Config.RemoveDecals and obj:IsA("Decal") then
        SaveProperty(obj, "Transparency"); obj.Transparency = 1
    end
    if Config.DisableParticles and (obj:IsA("ParticleEmitter") or obj:IsA("Trail") or obj:IsA("Smoke") or obj:IsA("Fire") or obj:IsA("Sparkles")) then
        SaveProperty(obj, "Enabled"); obj.Enabled = false
    end
end

local function ApplyGraphics()
    RestoreGraphics()
    local descs = Workspace:GetDescendants()
    for i, obj in ipairs(descs) do
        ApplyGraphicsToObject(obj)
        if i % 500 == 0 then task.wait() end
    end
    ApplyLighting()
end

table.insert(Connections, Workspace.DescendantAdded:Connect(function(d)
    if Config.FPSBoost or Config.RemoveTextures or Config.RemoveDecals or Config.DisableParticles then
        ApplyGraphicsToObject(d)
    end
end))

--==================================================
-- DASH (SUBSTEPS)
--==================================================
local LastDash = 0
local function Dash()
    if not GetCharacter() then return end
    if os.clock() - LastDash < Config.DashCooldown then return end
    LastDash = os.clock()
    local cam = Workspace.CurrentCamera
    if not cam then return end
    local dir = cam.CFrame.LookVector
    local horiz = Vector3.new(dir.X, 0, dir.Z)
    if horiz.Magnitude <= 0.001 then return end
    horiz = horiz.Unit

    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.FilterDescendantsInstances = {Character}

    local totalTime = 0.18
    local substeps = math.clamp(math.ceil(Config.DashSpeed / 40), 1, 8)
    local stepTime = totalTime / substeps
    local stepSpeed = Config.DashSpeed

    task.spawn(function()
        local myRoot = RootPart
        for _ = 1, substeps do
            if not Running or not myRoot or not myRoot.Parent then break end
            local lookDist = stepSpeed * stepTime + WALL_MARGIN
            local hit = Workspace:Raycast(myRoot.Position, horiz * lookDist, params)
            if hit and hit.Distance <= lookDist then break end
            local bv = Instance.new("BodyVelocity")
            bv.MaxForce = Vector3.new(math.huge, 0, math.huge)
            bv.Velocity = horiz * stepSpeed
            bv.Parent = myRoot
            task.delay(stepTime, function() if bv then bv:Destroy() end end)
            task.wait(stepTime)
        end
    end)
end

table.insert(Connections, RunService.Heartbeat:Connect(function()
    if Config.SpamDash and Running then Dash() end
end))

--==================================================
-- DASH BUTTON MOBILE
--==================================================
local DashGui
local function CreateDashButton()
    if not UserInputService.TouchEnabled then return end
    local pg = LocalPlayer:WaitForChild("PlayerGui")
    if pg:FindFirstChild("APE_DASH_GUI") then pg.APE_DASH_GUI:Destroy() end
    DashGui = Instance.new("ScreenGui")
    DashGui.Name = "APE_DASH_GUI"; DashGui.ResetOnSpawn = false
    DashGui.Parent = gethui and gethui() or pg

    local btn = Instance.new("TextButton")
    btn.Size = UDim2.fromOffset(75,75); btn.Position = UDim2.new(1,-110,1,-190)
    btn.BackgroundColor3 = Color3.fromRGB(35,35,45); btn.BackgroundTransparency = 0.1
    btn.Text = "DASH"; btn.TextColor3 = Color3.new(1,1,1); btn.TextSize = 18
    btn.Font = Enum.Font.GothamBold; btn.Parent = DashGui
    Instance.new("UICorner", btn).CornerRadius = UDim.new(1,0)
    local s = Instance.new("UIStroke", btn)
    s.Color = Color3.fromRGB(130,90,255); s.Thickness = 2
    btn.Activated:Connect(Dash)
end
CreateDashButton()

--==================================================
-- WALL CLIMB
--==================================================
local function WallClimb()
    if not Config.WallClimb or Config.Noclip or not GetCharacter() then return end
    if Humanoid.MoveDirection.Magnitude < 0.1 then return end
    local cam = Workspace.CurrentCamera
    if not cam then return end
    local look = cam.CFrame.LookVector
    local horizLook = Vector3.new(look.X, 0, look.Z)
    if horizLook.Magnitude < 0.001 then return end
    horizLook = horizLook.Unit
    local params = RaycastParams.new()
    params.FilterType = Enum.RaycastFilterType.Exclude
    params.FilterDescendantsInstances = {Character}
    if Workspace:Raycast(RootPart.Position, horizLook * 3, params) then
        RootPart.AssemblyLinearVelocity = Vector3.new(horizLook.X * 6, Config.ClimbSpeed, horizLook.Z * 6)
    end
end

--==================================================
-- FPS COUNTER
--==================================================
local FPS, FrameCount, LastFPSUpdate = 0, 0, os.clock()
local FPSGui, FPSLabel
local function CreateFPSCounter()
    if FPSGui then FPSGui:Destroy(); FPSGui = nil end
    if not Config.FPSCounter then return end
    FPSGui = Instance.new("ScreenGui")
    FPSGui.Name = "APE_FPS_COUNTER"; FPSGui.ResetOnSpawn = false
    FPSGui.Parent = gethui and gethui() or LocalPlayer:WaitForChild("PlayerGui")
    FPSLabel = Instance.new("TextLabel")
    FPSLabel.Size = UDim2.fromOffset(150,35); FPSLabel.Position = UDim2.fromOffset(15,15)
    FPSLabel.BackgroundColor3 = Color3.fromRGB(20,20,25); FPSLabel.BackgroundTransparency = 0.15
    FPSLabel.TextColor3 = Color3.fromRGB(100,255,140); FPSLabel.TextSize = 16
    FPSLabel.Font = Enum.Font.GothamBold; FPSLabel.Text = "FPS: --"
    FPSLabel.Parent = FPSGui
    Instance.new("UICorner", FPSLabel).CornerRadius = UDim.new(0,8)
end

local function BindFPSReconnect()
    local pg = LocalPlayer:WaitForChild("PlayerGui")
    table.insert(Connections, pg.ChildRemoved:Connect(function(child)
        if child.Name == "APE_FPS_COUNTER" and Config.FPSCounter then
            task.wait(0.1); CreateFPSCounter()
        end
    end))
end
BindFPSReconnect()

table.insert(Connections, RunService.RenderStepped:Connect(function()
    if not Running or not Config.FPSCounter then return end
    FrameCount += 1
    local now = os.clock()
    if now - LastFPSUpdate >= 1 then
        FPS = FrameCount; FrameCount = 0; LastFPSUpdate = now
        if FPSLabel and FPSLabel.Parent then FPSLabel.Text = "FPS: " .. FPS end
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
-- INPUT GERAL
--==================================================
table.insert(Connections, UserInputService.InputBegan:Connect(function(input, processed)
    if processed or not Running then return end
    if input.KeyCode == Enum.KeyCode.Q then Dash()
    elseif input.KeyCode == Enum.KeyCode.N then
        local opt = Fluent.Options.Noclip
        if opt then opt:SetValue(not Config.Noclip) else SetNoclip(not Config.Noclip) end
    elseif input.KeyCode == Enum.KeyCode.E then
        local opt = Fluent.Options.ESP
        if opt then opt:SetValue(not Config.ESP) else Config.ESP = not Config.ESP; RefreshESP() end
    end
end))

--==================================================
-- MOVEMENT LOOP
--==================================================
local UnstuckTick = 0
table.insert(Connections, RunService.Stepped:Connect(function()
    if not Running or not GetCharacter() then return end
    if Config.Speed then Humanoid.WalkSpeed = Config.SpeedValue end
    if Config.Jump then
        Humanoid.UseJumpPower = true
        Humanoid.JumpPower = Config.JumpValue
    end
    if Humanoid.FloorMaterial == Enum.Material.Air then
        local vel = RootPart.AssemblyLinearVelocity
        local horizVel = Vector3.new(vel.X, 0, vel.Z)
        local speed = math.max(horizVel.Magnitude, Humanoid.WalkSpeed)
        local mdir = Humanoid.MoveDirection
        if mdir.Magnitude > 0 then
            local safe = mdir.Unit
            if Config.AirSpeed then
                if Config.AntiTunnel then
                    RootPart.AssemblyLinearVelocity = GetSafeVelocity(safe, Config.AirSpeedValue, vel)
                else
                    RootPart.AssemblyLinearVelocity = Vector3.new(safe.X*Config.AirSpeedValue, vel.Y, safe.Z*Config.AirSpeedValue)
                end
            elseif Config.AirControl then
                if Config.AntiTunnel then
                    RootPart.AssemblyLinearVelocity = GetSafeVelocity(safe, speed, vel)
                else
                    RootPart.AssemblyLinearVelocity = Vector3.new(safe.X*speed, vel.Y, safe.Z*speed)
                end
            end
        end
    end
    UpdateNoclip()
    WallClimb()
    UnstuckTick += 1
    if UnstuckTick >= 15 then UnstuckTick = 0; CheckUnstuck() end
end))

--==================================================
-- FORCE FOV
--==================================================
local OriginalFOV = Workspace.CurrentCamera and Workspace.CurrentCamera.FieldOfView or 70
table.insert(Connections, RunService.RenderStepped:Connect(function()
    if not Running then return end
    local cam = Workspace.CurrentCamera
    if cam and Config.ForceFOV then cam.FieldOfView = Config.FOV end
end))

--==================================================
-- CONFIG MANAGER
--==================================================
local ConfigFolder = "ApeVanguard"
local ConfigPath = ConfigFolder .. "/Configs"
local SelectedConfig
local ConfigDropdown

local function FS_OK()
    return type(makefolder)=="function" and type(isfolder)=="function" and type(writefile)=="function"
       and type(readfile)=="function" and type(listfiles)=="function"
end

local function PrepareFolders()
    if not FS_OK() then return false end
    pcall(function()
        if not isfolder(ConfigFolder) then makefolder(ConfigFolder) end
        if not isfolder(ConfigPath) then makefolder(ConfigPath) end
    end)
    return isfolder(ConfigPath)
end

local function SanitizeName(name)
    if type(name) ~= "string" then return nil end
    name = name:gsub("^%s+", ""):gsub("%s+$", "")
    name = name:gsub("[^%w_%- ]", ""):gsub("%s+", "_")
    name = name:sub(1, 40)
    if name == "" then return nil end
    return name
end

local function GetConfigFiles()
    if not PrepareFolders() then return {} end
    local files = {}
    local ok2, list = pcall(listfiles, ConfigPath)
    if not ok2 or type(list) ~= "table" then return files end
    for _, path in ipairs(list) do
        local n = path:match("([^/\\]+)%.json$")
        if n then table.insert(files, n) end
    end
    table.sort(files); return files
end

local function UpdateDropdown()
    local files = GetConfigFiles()
    if ConfigDropdown then pcall(function() ConfigDropdown:SetValues(files) end) end
    return files
end

local function SaveNamedConfig(name)
    if not PrepareFolders() then Notify("Config", "Sem suporte a arquivos.", 5); return false end
    name = SanitizeName(name)
    if not name then Notify("Config", "Nome inválido.", 4); return false end
    local path = ConfigPath .. "/" .. name .. ".json"
    local ok2, encoded = pcall(function() return HttpService:JSONEncode(Config) end)
    if not ok2 then Notify("Erro", "Falha ao serializar.", 4); return false end
    local saved, err = pcall(writefile, path, encoded)
    if not saved then Notify("Erro", tostring(err), 5); return false end
    SelectedConfig = name; UpdateDropdown()
    Notify("Config", "Salva: " .. name, 4); return true
end

local function LoadNamedConfig(name)
    if not PrepareFolders() then Notify("Erro", "Sistema indisponível.", 4); return false end
    name = SanitizeName(name)
    if not name then Notify("Config", "Selecione uma config.", 4); return false end
    local path = ConfigPath .. "/" .. name .. ".json"
    local ok2, content = pcall(readfile, path)
    if not ok2 then Notify("Erro", "Falha ao ler.", 4); return false end
    local dok, data = pcall(function() return HttpService:JSONDecode(content) end)
    if not dok or type(data) ~= "table" then Notify("Erro", "Arquivo inválido.", 4); return false end
    for k, dv in pairs(Defaults) do
        if type(data[k]) == type(dv) then Config[k] = data[k] end
    end
    SelectedConfig = name
    Notify("Config", "Carregando: " .. name, 4); return true
end

local function DeleteNamedConfig(name)
    if not PrepareFolders() or type(delfile) ~= "function" then
        Notify("Erro", "Sem suporte.", 5); return false
    end
    name = SanitizeName(name)
    if not name then return false end
    local path = ConfigPath .. "/" .. name .. ".json"
    local ok2, err = pcall(delfile, path)
    if not ok2 then Notify("Erro", tostring(err), 5); return false end
    if SelectedConfig == name then SelectedConfig = nil end
    UpdateDropdown(); Notify("Config", "Excluída: " .. name, 4); return true
end

local OptionMap = {
    ESP="ESP", ESPShowPlayers="ESPShowPlayers", ESPShowNPCs="ESPShowNPCs",
    ESPBox="ESPBox", ESPCornerBox="ESPCornerBox", ESPName="ESPName",
    ESPDistance="ESPDistance", ESPHealth="ESPHealth", ESPSkeleton="ESPSkeleton",
    ESPTracer="ESPTracer", ESPHighlight="ESPHighlight", ESPMaxDistance="ESPMaxDistance",
    Fullbright="Fullbright", ForceFOV="FOV", FOV="FOVValue",
    Speed="Speed", SpeedValue="SpeedValue", Jump="Jump", JumpValue="JumpValue",
    AirSpeed="AirSpeed", AirSpeedValue="AirSpeedValue", AirControl="AirControl",
    Noclip="Noclip", WallClimb="WallClimb", ClimbSpeed="ClimbSpeed",
    DashSpeed="DashSpeed", DashCooldown="DashCooldown", SpamDash="SpamDash",
    AntiAFK="AntiAFK", AntiTunnel="AntiTunnel", AutoUnstuck="AutoUnstuck",
    RemoveBlindness="RemoveBlindness",
    FPSBoost="FPSBoost", RemoveTextures="Textures", RemoveDecals="Decals",
    DisableShadows="Shadows", DisableParticles="Particles", DisableFog="Fog",
    FPSCounter="FPSCounter"
}

local function ApplyAllSettings()
    for cfgKey, optKey in pairs(OptionMap) do
        local opt = Fluent.Options[optKey]
        if opt and opt.SetValue then
            pcall(function() opt:SetValue(Config[cfgKey]) end)
        end
    end
    ApplyLighting(); ApplyGraphics(); SetNoclip(Config.Noclip)
    RefreshESP(); CreateFPSCounter()
    Notify("APE VANGUARD", "Config aplicada.", 4)
end

local function LoadAndApply(name)
    if LoadNamedConfig(name) then ApplyAllSettings() end
end

--==================================================
-- UI
--==================================================
Tabs.Visual:AddSection("Removedor de Cegueira (Tela Preta)")
Tabs.Visual:AddToggle("RemoveBlindness", { Title = "Anti-Blindness Automático", Default = Config.RemoveBlindness,
    Callback = function(v) Config.RemoveBlindness = v; if v then ClearAllBlindness() end end })
Tabs.Visual:AddParagraph({ Title = "Dica", Content = "Se a tela ficar preta mesmo com o automático ligado,\naperte a tecla B para forçar a limpeza." })

Tabs.Visual:AddSection("ESP - Alvos")
Tabs.Visual:AddToggle("ESP", { Title = "Ativar ESP", Default = Config.ESP,
    Callback = function(v) Config.ESP = v; RefreshESP() end })
Tabs.Visual:AddToggle("ESPShowPlayers", { Title = "Mostrar Jogadores", Default = Config.ESPShowPlayers,
    Callback = function(v) Config.ESPShowPlayers = v; RefreshESP() end })
Tabs.Visual:AddToggle("ESPShowNPCs", { Title = "Mostrar NPCs / Monstros", Default = Config.ESPShowNPCs,
    Callback = function(v) Config.ESPShowNPCs = v; RefreshESP() end })

Tabs.Visual:AddSection("ESP - Elementos")
Tabs.Visual:AddToggle("ESPBox", { Title = "Caixa (Box)", Default = Config.ESPBox,
    Callback = function(v) Config.ESPBox = v; RefreshESP() end })
Tabs.Visual:AddToggle("ESPCornerBox", { Title = "Caixa de Cantos", Default = Config.ESPCornerBox,
    Callback = function(v) Config.ESPCornerBox = v; RefreshESP() end })
Tabs.Visual:AddToggle("ESPName", { Title = "Nome", Default = Config.ESPName,
    Callback = function(v) Config.ESPName = v; RefreshESP() end })
Tabs.Visual:AddToggle("ESPDistance", { Title = "Distância", Default = Config.ESPDistance,
    Callback = function(v) Config.ESPDistance = v; RefreshESP() end })
Tabs.Visual:AddToggle("ESPHealth", { Title = "Barra de Vida", Default = Config.ESPHealth,
    Callback = function(v) Config.ESPHealth = v; RefreshESP() end })
Tabs.Visual:AddToggle("ESPSkeleton", { Title = "Esqueleto (Skeleton)", Default = Config.ESPSkeleton,
    Callback = function(v) Config.ESPSkeleton = v; RefreshESP() end })
Tabs.Visual:AddToggle("ESPTracer", { Title = "Tracer (linha até alvo)", Default = Config.ESPTracer,
    Callback = function(v) Config.ESPTracer = v; RefreshESP() end })
Tabs.Visual:AddToggle("ESPHighlight", { Title = "Highlight (brilho)", Default = Config.ESPHighlight,
    Callback = function(v) Config.ESPHighlight = v; RefreshESP() end })

Tabs.Visual:AddSection("ESP - Alcance")
Tabs.Visual:AddSlider("ESPMaxDistance", { Title = "Distância máxima", Default = Config.ESPMaxDistance,
    Min = 100, Max = 3000, Rounding = 0,
    Callback = function(v) Config.ESPMaxDistance = v end })

Tabs.Visual:AddSection("Lighting")
Tabs.Visual:AddToggle("Fullbright", { Title = "Fullbright", Default = Config.Fullbright,
    Callback = function(v) Config.Fullbright = v; ApplyLighting() end })
Tabs.Visual:AddToggle("FOV", { Title = "Forçar FOV", Default = Config.ForceFOV,
    Callback = function(v) Config.ForceFOV = v
        if not v and Workspace.CurrentCamera then Workspace.CurrentCamera.FieldOfView = OriginalFOV end
    end })
Tabs.Visual:AddSlider("FOVValue", { Title = "Valor do FOV", Default = Config.FOV, Min = 40, Max = 120, Rounding = 0,
    Callback = function(v) Config.FOV = v end })

Tabs.Player:AddSection("Movement")
Tabs.Player:AddToggle("Speed", { Title = "Speed", Default = Config.Speed,
    Callback = function(v) Config.Speed = v end })
Tabs.Player:AddSlider("SpeedValue", { Title = "Velocidade", Default = Config.SpeedValue, Min = 16, Max = 500, Rounding = 0,
    Callback = function(v) Config.SpeedValue = v end })
Tabs.Player:AddToggle("Jump", { Title = "Super Jump", Default = Config.Jump,
    Callback = function(v) Config.Jump = v end })
Tabs.Player:AddSlider("JumpValue", { Title = "Força do pulo", Default = Config.JumpValue, Min = 50, Max = 300, Rounding = 0,
    Callback = function(v) Config.JumpValue = v end })
Tabs.Player:AddToggle("AirSpeed", { Title = "Air Speed", Default = Config.AirSpeed,
    Callback = function(v) Config.AirSpeed = v end })
Tabs.Player:AddSlider("AirSpeedValue", { Title = "Velocidade no ar", Default = Config.AirSpeedValue, Min = 16, Max = 300, Rounding = 0,
    Callback = function(v) Config.AirSpeedValue = v end })
Tabs.Player:AddToggle("AirControl", { Title = "Air Control", Default = Config.AirControl,
    Callback = function(v) Config.AirControl = v end })

Tabs.Movement:AddSection("Anti-Tunnel")
Tabs.Movement:AddToggle("AntiTunnel", { Title = "Anti-Tunnel (não atravessa parede)", Default = Config.AntiTunnel,
    Callback = function(v) Config.AntiTunnel = v end })
Tabs.Movement:AddToggle("AutoUnstuck", { Title = "Auto-Unstuck (se prender)", Default = Config.AutoUnstuck,
    Callback = function(v) Config.AutoUnstuck = v end })

Tabs.Movement:AddSection("Dash")
Tabs.Movement:AddToggle("SpamDash", { Title = "Spam Dash (Infinito)", Default = Config.SpamDash,
    Callback = function(v) Config.SpamDash = v end })
Tabs.Movement:AddSlider("DashSpeed", { Title = "Dash Speed", Default = Config.DashSpeed, Min = 50, Max = 300, Rounding = 0,
    Callback = function(v) Config.DashSpeed = v end })
Tabs.Movement:AddSlider("DashCooldown", { Title = "Dash Cooldown", Default = Config.DashCooldown, Min = 0, Max = 5, Rounding = 1,
    Callback = function(v) Config.DashCooldown = v end })
Tabs.Movement:AddButton({ Title = "Executar Dash", Description = "Atalho: Q", Callback = Dash })

Tabs.Movement:AddSection("Noclip")
Tabs.Movement:AddToggle("Noclip", { Title = "Noclip", Default = Config.Noclip,
    Callback = function(v) SetNoclip(v) end })
Tabs.Movement:AddParagraph({ Title = "Atalhos",
    Content = "Q = Dash | N = Noclip | E = ESP | B = Limpar Tela Preta | RightControl = Minimizar" })

Tabs.Movement:AddSection("Wall Climb")
Tabs.Movement:AddToggle("WallClimb", { Title = "Wall Climb", Default = Config.WallClimb,
    Callback = function(v) Config.WallClimb = v end })
Tabs.Movement:AddSlider("ClimbSpeed", { Title = "Climb Speed", Default = Config.ClimbSpeed, Min = 10, Max = 150, Rounding = 0,
    Callback = function(v) Config.ClimbSpeed = v end })

Tabs.Survival:AddToggle("AntiAFK", { Title = "Anti AFK", Default = Config.AntiAFK,
    Callback = function(v) Config.AntiAFK = v end })

Tabs.Performance:AddSection("FPS Boost")
Tabs.Performance:AddToggle("FPSBoost", { Title = "FPS Boost", Default = Config.FPSBoost,
    Callback = function(v) Config.FPSBoost = v; ApplyGraphics() end })
Tabs.Performance:AddToggle("Textures", { Title = "Remover Texturas", Default = Config.RemoveTextures,
    Callback = function(v) Config.RemoveTextures = v; ApplyGraphics() end })
Tabs.Performance:AddToggle("Decals", { Title = "Remover Decals", Default = Config.RemoveDecals,
    Callback = function(v) Config.RemoveDecals = v; ApplyGraphics() end })
Tabs.Performance:AddToggle("Shadows", { Title = "Desabilitar Sombras", Default = Config.DisableShadows,
    Callback = function(v) Config.DisableShadows = v; ApplyLighting() end })
Tabs.Performance:AddToggle("Particles", { Title = "Desabilitar Partículas", Default = Config.DisableParticles,
    Callback = function(v) Config.DisableParticles = v; ApplyGraphics() end })
Tabs.Performance:AddToggle("Fog", { Title = "Desabilitar Fog", Default = Config.DisableFog,
    Callback = function(v) Config.DisableFog = v; ApplyLighting() end })
Tabs.Performance:AddToggle("FPSCounter", { Title = "FPS Counter", Default = Config.FPSCounter,
    Callback = function(v) Config.FPSCounter = v; CreateFPSCounter() end })

Tabs.Configurations:AddSection("Gerenciador")
Tabs.Configurations:AddInput("ConfigNameInput", { Title = "Nome da config", Default = "",
    Placeholder = "Ex: MinhaConfig", Numeric = false, Finished = false, Callback = function() end })
Tabs.Configurations:AddDropdown("ConfigSelector", { Title = "Selecionar", Values = GetConfigFiles(),
    Multi = false, Default = nil, Callback = function(v) SelectedConfig = v end })
ConfigDropdown = Fluent.Options.ConfigSelector

Tabs.Configurations:AddButton({ Title = "Salvar", Callback = function()
    local o = Fluent.Options.ConfigNameInput
    SaveNamedConfig(o and o.Value or "")
end })
Tabs.Configurations:AddButton({ Title = "Carregar", Callback = function()
    if not SelectedConfig then Notify("Config", "Selecione primeiro.", 4); return end
    LoadAndApply(SelectedConfig)
end })
Tabs.Configurations:AddButton({ Title = "Excluir", Callback = function()
    if not SelectedConfig then return end
    DeleteNamedConfig(SelectedConfig)
end })
Tabs.Configurations:AddButton({ Title = "Atualizar lista", Callback = function()
    local f = UpdateDropdown()
    Notify("Config", #f .. " config(s) encontrada(s).", 4)
end })
Tabs.Configurations:AddSection("Padrão")
Tabs.Configurations:AddButton({ Title = "Restaurar padrões", Callback = function()
    ResetTable(Config, Defaults); ApplyAllSettings()
end })

--==================================================
-- CLEANUP & INIT
--==================================================
local function Cleanup()
    if not Running then return end
    Running = false
    Config.ESP=false; Config.Noclip=false; Config.WallClimb=false
    Config.Speed=false; Config.Jump=false; Config.SpamDash=false
    RemoveAllESP()
    SetNoclip(false); RestoreMovement(); RestoreGraphics()
    Config.Fullbright=false; Config.DisableShadows=false; Config.DisableFog=false
    ApplyLighting()
    if Workspace.CurrentCamera then Workspace.CurrentCamera.FieldOfView = OriginalFOV end
    if DashGui then DashGui:Destroy() end
    if FPSGui then FPSGui:Destroy() end
    if SpeedWatcherConnection then SpeedWatcherConnection:Disconnect() end
    for _, c in ipairs(Connections) do pcall(function() c:Disconnect() end) end
    table.clear(Connections)
    pcall(function() Fluent:Destroy() end)
    Env.APE_VANGUARD_CLEANUP = nil
    print("[APE VANGUARD] Cleanup concluído.")
end
Env.APE_VANGUARD_CLEANUP = Cleanup

ApplyLighting(); ApplyGraphics(); UpdateDropdown(); Window:SelectTab(1)

if not HasDrawing then
    Notify("ESP", "Seu executor não suporta Drawing.\nApenas Highlight funciona.", 6)
end

ClearAllBlindness() -- Tenta limpar ao iniciar

Notify("APE VANGUARD HUB", "V9.4 Blindness Remover carregado!", 6)
print("APE VANGUARD HUB V9.4 LOADED")
