--[[
    Rezy Hub v1.0
    by https://t.me/liksi04
]]

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local StatsService = game:GetService("Stats")
local UIS = game:GetService("UserInputService")
local Lighting = game:GetService("Lighting")
local VirtualInputManager = game:GetService("VirtualInputManager")
local HttpService = game:GetService("HttpService")

local player = Players.LocalPlayer

if player.PlayerGui:FindFirstChild("RezyHub") then
    player.PlayerGui:FindFirstChild("RezyHub"):Destroy()
end

if player.PlayerGui:FindFirstChild("MenuPro") then
    player.PlayerGui:FindFirstChild("MenuPro"):Destroy()
end

local AUTOEXEC_FILENAME = "RezyHub_AutoExec.lua"
local SCRIPT_SOURCE_URL = ""
local SAVE_FILENAME = "RezyHub_Settings.json"

-- ============ SAVE / LOAD SYSTEM ============
local SavedSettings = {
    SpeedBoost = false,
    GalaxyMode = false,
    BoostSpeed = 31,
    Gravity = 70,
    HopPower = 35,
    AntiRagdoll = false,
    HitboxExpander = false,
    AdminSpammer = false,
    XRayOptimizer = false,
    BaseTimeESP = false,
    PlayerESP = false,
    ShowFPSPing = true,
    AutoInject = false,
    Booster = false,
}

local function HasFileSupport()
    return (typeof(writefile) == "function" and typeof(readfile) == "function" and typeof(isfile) == "function")
end

local function SaveSettings()
    if not HasFileSupport() then return end
    pcall(function()
        writefile(SAVE_FILENAME, HttpService:JSONEncode(SavedSettings))
    end)
end

local function LoadSettings()
    if not HasFileSupport() then return end
    pcall(function()
        if isfile(SAVE_FILENAME) then
            local data = HttpService:JSONDecode(readfile(SAVE_FILENAME))
            for k, v in pairs(data) do
                SavedSettings[k] = v
            end
        end
    end)
end

LoadSettings()

local function IsAutoInjectEnabled()
    if not HasFileSupport() then return false end
    local ok, result = pcall(function() return isfile("autoexec/" .. AUTOEXEC_FILENAME) end)
    return ok and result
end

local function EnableAutoInject()
    if not HasFileSupport() then return false end
    local sc = '--[[ Rezy Hub Auto-Inject ]]\nrepeat task.wait(1) until game:IsLoaded()\ntask.wait(3)\n'
    if SCRIPT_SOURCE_URL ~= "" then sc = sc .. 'pcall(function() loadstring(game:HttpGet("' .. SCRIPT_SOURCE_URL .. '"))() end)\n' end
    local ok = pcall(function() writefile("autoexec/" .. AUTOEXEC_FILENAME, sc) end)
    if not ok then pcall(function() makefolder("autoexec") writefile("autoexec/" .. AUTOEXEC_FILENAME, sc) end) end
    return ok
end

local function DisableAutoInject()
    if not HasFileSupport() then return false end
    local ok = pcall(function() if isfile("autoexec/" .. AUTOEXEC_FILENAME) then delfile("autoexec/" .. AUTOEXEC_FILENAME) end end)
    return ok
end

local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "RezyHub"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.DisplayOrder = 999
ScreenGui.Parent = player.PlayerGui

local C = {
    bg = Color3.fromRGB(10, 10, 20), bar = Color3.fromRGB(14, 14, 28),
    accent = Color3.fromRGB(0, 110, 255), accentGlow = Color3.fromRGB(60, 160, 255),
    tabBg = Color3.fromRGB(14, 14, 26), tabActive = Color3.fromRGB(0, 90, 220),
    tabHover = Color3.fromRGB(24, 24, 48), contentBg = Color3.fromRGB(10, 10, 22),
    card = Color3.fromRGB(18, 18, 36), cardHover = Color3.fromRGB(26, 26, 52),
    text = Color3.fromRGB(215, 220, 240), textDim = Color3.fromRGB(120, 125, 160),
    border = Color3.fromRGB(0, 85, 210), borderDim = Color3.fromRGB(0, 55, 140),
    toggleOn = Color3.fromRGB(0, 130, 255), toggleOff = Color3.fromRGB(40, 40, 65),
    white = Color3.fromRGB(255, 255, 255), sliderTrack = Color3.fromRGB(28, 28, 55),
    menuTitle = Color3.fromRGB(16, 16, 32),
}

local function corner(p, r) local c = Instance.new("UICorner") c.CornerRadius = UDim.new(0, r or 8) c.Parent = p end
local function stroke(p, col, th, tr) local s = Instance.new("UIStroke") s.Color = col or C.border s.Thickness = th or 1.5 s.Transparency = tr or 0.25 s.ApplyStrokeMode = Enum.ApplyStrokeMode.Border s.Parent = p return s end
local function tw(obj, ti, props) local t = TweenService:Create(obj, ti, props) t:Play() return t end

local quickIn = TweenInfo.new(0.2, Enum.EasingStyle.Quart, Enum.EasingDirection.Out)
local quickOut = TweenInfo.new(0.18, Enum.EasingStyle.Quart, Enum.EasingDirection.In)
local smooth = TweenInfo.new(0.35, Enum.EasingStyle.Quart, Enum.EasingDirection.Out)
local glowTI = TweenInfo.new(1.8, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut)

local originalTransparency = {}
local xrayEnabled = false
local optimizerActive = false
local TimeEspActive = false
local ActiveLabels = {}
local LastUpdateTime = 0
local TimerScanIndex = 0
local TimerDescendants = {}
local SCAN_BATCH_SIZE = 50
local LastFullScan = 0
local FULL_SCAN_INTERVAL = 5
local TrackedTimerConnections = {}
local PlayerEspActive = false
local PlayerEspObjects = {}
local ESP_COLOR = Color3.fromRGB(0, 200, 255)
local BoosterScreenGui = nil
local BoosterConnections = {}
local BoosterActive = false
local AdminSpammerActive = false

-- ============ ANTI RAGDOLL ============
local AntiRagdollActive = false
local AntiRagdollHeartbeat = nil
local AntiRagdollCharConn = nil
local AntiRagdollStateConn = nil

local BlockedStates = {
    Enum.HumanoidStateType.Physics,
    Enum.HumanoidStateType.Ragdoll,
    Enum.HumanoidStateType.FallingDown,
    Enum.HumanoidStateType.PlatformStanding
}

local function AR_RestoreMotor6D(character)
    for _, descendant in pairs(character:GetDescendants()) do
        if descendant:IsA("Motor6D") then descendant.Enabled = true end
        if descendant:IsA("BallSocketConstraint") or descendant:IsA("HingeConstraint") then pcall(function() descendant.Enabled = false end) end
    end
end

local function AR_ResetVelocity(character)
    for _, part in pairs(character:GetDescendants()) do
        if part:IsA("BasePart") then part.Velocity = Vector3.new(0,0,0) part.RotVelocity = Vector3.new(0,0,0) part.AssemblyLinearVelocity = Vector3.new(0,0,0) part.AssemblyAngularVelocity = Vector3.new(0,0,0) end
    end
end

local function AR_RestoreCamera(character)
    local humanoid = character:FindFirstChildOfClass("Humanoid")
    if humanoid then workspace.CurrentCamera.CameraSubject = humanoid workspace.CurrentCamera.CameraType = Enum.CameraType.Custom end
end

local function AR_RestoreControls()
    pcall(function() local PlayerModule = player.PlayerScripts:FindFirstChild("PlayerModule") if PlayerModule then require(PlayerModule):GetControls():Enable() end end)
end

local function AR_DisableBlockedStates(humanoid) for _, state in ipairs(BlockedStates) do humanoid:SetStateEnabled(state, false) end end
local function AR_EnableBlockedStates(humanoid) for _, state in ipairs(BlockedStates) do humanoid:SetStateEnabled(state, true) end end

local function AR_Heartbeat()
    if not AntiRagdollActive then return end
    local character = player.Character if not character then return end
    local humanoid = character:FindFirstChildOfClass("Humanoid") if not humanoid then return end
    local rootPart = character:FindFirstChild("HumanoidRootPart")
    local currentState = humanoid:GetState()
    for _, blockedState in ipairs(BlockedStates) do
        if currentState == blockedState then
            humanoid:ChangeState(Enum.HumanoidStateType.Running)
            AR_RestoreMotor6D(character) AR_ResetVelocity(character) AR_RestoreCamera(character) AR_RestoreControls()
            if rootPart then local cf = rootPart.CFrame local x,y,z = cf:ToEulerAnglesXYZ() if math.abs(x) > 0.5 or math.abs(z) > 0.5 then rootPart.CFrame = CFrame.new(cf.Position)*CFrame.Angles(0,y,0) end end
            break
        end
    end
end

local function AR_OnCharacterAdded(character)
    if not AntiRagdollActive then return end
    local humanoid = character:WaitForChild("Humanoid",10) if not humanoid then return end
    AR_DisableBlockedStates(humanoid)
    if AntiRagdollStateConn then AntiRagdollStateConn:Disconnect() end
    AntiRagdollStateConn = humanoid.StateChanged:Connect(function(_,newState) if not AntiRagdollActive then return end for _,bs in ipairs(BlockedStates) do if newState == bs then task.defer(function() humanoid:ChangeState(Enum.HumanoidStateType.Running) end) break end end end)
end

local function EnableAntiRagdoll()
    if AntiRagdollActive then return end AntiRagdollActive = true
    if AntiRagdollHeartbeat then AntiRagdollHeartbeat:Disconnect() end
    AntiRagdollHeartbeat = RunService.Heartbeat:Connect(AR_Heartbeat)
    if AntiRagdollCharConn then AntiRagdollCharConn:Disconnect() end
    AntiRagdollCharConn = player.CharacterAdded:Connect(function(c) task.spawn(function() AR_OnCharacterAdded(c) end) end)
    if player.Character then task.spawn(function() AR_OnCharacterAdded(player.Character) end) end
end

local function DisableAntiRagdoll()
    AntiRagdollActive = false
    if AntiRagdollHeartbeat then AntiRagdollHeartbeat:Disconnect() AntiRagdollHeartbeat = nil end
    if AntiRagdollCharConn then AntiRagdollCharConn:Disconnect() AntiRagdollCharConn = nil end
    if AntiRagdollStateConn then AntiRagdollStateConn:Disconnect() AntiRagdollStateConn = nil end
    local character = player.Character
    if character then local humanoid = character:FindFirstChildOfClass("Humanoid") if humanoid then AR_EnableBlockedStates(humanoid) end end
end

-- ============ HITBOX EXPANDER ============
local HitboxActive = false
local HITBOX_SIZE = 25
local HitboxObjects = {}
local HitboxConnection = nil
local HitboxPlayerAddedConn = nil
local HitboxPlayerRemovingConn = nil
local HitboxCharConns = {}
local HITBOX_COLOR = Color3.fromRGB(0, 120, 255)

local function ApplyHitbox(targetPlayer)
    if targetPlayer == player then return end
    if not targetPlayer.Character then return end
    local hrp = targetPlayer.Character:FindFirstChild("HumanoidRootPart") if not hrp then return end
    if hrp:FindFirstChild("RezyHitbox") then return end
    local origSize = hrp.Size local origTransparency = hrp.Transparency local origCanCollide = hrp.CanCollide local origMaterial = hrp.Material local origColor = hrp.Color
    hrp.Size = Vector3.new(HITBOX_SIZE, HITBOX_SIZE, HITBOX_SIZE) hrp.Transparency = 0.65 hrp.Color = HITBOX_COLOR hrp.CanCollide = false hrp.Material = Enum.Material.ForceField
    local box = Instance.new("SelectionBox") box.Name = "RezyHitbox" box.Adornee = hrp box.Color3 = HITBOX_COLOR box.LineThickness = 0.03 box.Transparency = 0.2 box.SurfaceColor3 = HITBOX_COLOR box.SurfaceTransparency = 0.75 box.Parent = hrp
    HitboxObjects[targetPlayer] = {OriginalSize=origSize,OriginalTransparency=origTransparency,OriginalCanCollide=origCanCollide,OriginalMaterial=origMaterial,OriginalColor=origColor,Box=box,Part=hrp}
end

local function RemoveHitbox(targetPlayer)
    if HitboxObjects[targetPlayer] then local data = HitboxObjects[targetPlayer] pcall(function() if data.Box and data.Box.Parent then data.Box:Destroy() end if data.Part and data.Part.Parent then data.Part.Size = data.OriginalSize data.Part.Transparency = data.OriginalTransparency data.Part.CanCollide = false data.Part.Material = data.OriginalMaterial data.Part.Color = data.OriginalColor end end) HitboxObjects[targetPlayer] = nil end
    if targetPlayer.Character then local hrp = targetPlayer.Character:FindFirstChild("HumanoidRootPart") if hrp then local existing = hrp:FindFirstChild("RezyHitbox") if existing then existing:Destroy() end end end
end

local function EnableHitbox()
    if HitboxActive then return end HitboxActive = true
    for _, p in ipairs(Players:GetPlayers()) do if p ~= player then ApplyHitbox(p) end end
    if HitboxConnection then HitboxConnection:Disconnect() end
    HitboxConnection = RunService.Heartbeat:Connect(function() if not HitboxActive then return end for _, p in ipairs(Players:GetPlayers()) do if p ~= player and p.Character then local hrp = p.Character:FindFirstChild("HumanoidRootPart") if hrp then if not hrp:FindFirstChild("RezyHitbox") then ApplyHitbox(p) end if hrp.Size ~= Vector3.new(HITBOX_SIZE, HITBOX_SIZE, HITBOX_SIZE) then hrp.Size = Vector3.new(HITBOX_SIZE, HITBOX_SIZE, HITBOX_SIZE) end hrp.CanCollide = false end end end end)
    if HitboxPlayerAddedConn then HitboxPlayerAddedConn:Disconnect() end
    HitboxPlayerAddedConn = Players.PlayerAdded:Connect(function(p) if p == player then return end local conn = p.CharacterAdded:Connect(function() task.wait(0.5) if HitboxActive then ApplyHitbox(p) end end) HitboxCharConns[p] = conn task.wait(0.5) if HitboxActive and p.Character then ApplyHitbox(p) end end)
    if HitboxPlayerRemovingConn then HitboxPlayerRemovingConn:Disconnect() end
    HitboxPlayerRemovingConn = Players.PlayerRemoving:Connect(function(p) RemoveHitbox(p) if HitboxCharConns[p] then HitboxCharConns[p]:Disconnect() HitboxCharConns[p] = nil end end)
    for _, p in ipairs(Players:GetPlayers()) do if p ~= player and not HitboxCharConns[p] then HitboxCharConns[p] = p.CharacterAdded:Connect(function() task.wait(0.5) if HitboxActive then ApplyHitbox(p) end end) end end
end

local function DisableHitbox()
    HitboxActive = false
    if HitboxConnection then HitboxConnection:Disconnect() HitboxConnection = nil end
    if HitboxPlayerAddedConn then HitboxPlayerAddedConn:Disconnect() HitboxPlayerAddedConn = nil end
    if HitboxPlayerRemovingConn then HitboxPlayerRemovingConn:Disconnect() HitboxPlayerRemovingConn = nil end
    for p, conn in pairs(HitboxCharConns) do if conn then conn:Disconnect() end end HitboxCharConns = {}
    for p, _ in pairs(HitboxObjects) do RemoveHitbox(p) end HitboxObjects = {}
    for _, p in ipairs(Players:GetPlayers()) do if p ~= player and p.Character then local hrp = p.Character:FindFirstChild("HumanoidRootPart") if hrp then local box = hrp:FindFirstChild("RezyHitbox") if box then box:Destroy() end end end end
end

-- ============ ADMIN SPAMMER ============
local function EnableAdminSpammer()
    if AdminSpammerActive then return end AdminSpammerActive = true
    task.spawn(function()
        local ok, err = pcall(function()
            local code = game:HttpGet('https://pastefy.app/vpQxgvp2/raw', true)
            code = code:gsub('[Kk][Aa][Zz][Aa][Nn][Aa]%s*[Hh][Uu][Bb]', 'RezyAP') code = code:gsub('[Kk][Aa][Zz][Aa][Nn][Aa]', 'RezyAP') code = code:gsub('Rezy%s*Hub', 'RezyAP')
            code = code:gsub('"([^"]*)"', function(s) s = s:gsub('[Kk][Aa][Zz][Aa][Nn][Aa]%s*[Hh][Uu][Bb]', 'RezyAP') s = s:gsub('[Kk][Aa][Zz][Aa][Nn][Aa]', 'RezyAP') s = s:gsub('Rezy%s*Hub', 'RezyAP') return '"' .. s .. '"' end)
            code = code:gsub("'([^']*)'", function(s) s = s:gsub('[Kk][Aa][Zz][Aa][Nn][Aa]%s*[Hh][Uu][Bb]', 'RezyAP') s = s:gsub('[Kk][Aa][Zz][Aa][Nn][Aa]', 'RezyAP') s = s:gsub('Rezy%s*Hub', 'RezyAP') return "'" .. s .. "'" end)
            code = code:gsub('Color3%.new%((%d+%.?%d*)%s*,%s*(%d+%.?%d*)%s*,%s*(%d+%.?%d*)%)', function(r, g, b) local R, G, B = math.floor(tonumber(r)*255), math.floor(tonumber(g)*255), math.floor(tonumber(b)*255) if R >= 200 and G >= 200 and B >= 200 then return string.format('Color3.fromRGB(%d, %d, %d)', R, G, B) end if math.abs(R-G) <= 15 and math.abs(G-B) <= 15 then if R <= 20 then return 'Color3.fromRGB(4, 6, 20)' elseif R <= 35 then return 'Color3.fromRGB(8, 12, 32)' elseif R <= 55 then return 'Color3.fromRGB(12, 18, 45)' elseif R <= 80 then return 'Color3.fromRGB(18, 25, 58)' elseif R <= 120 then return 'Color3.fromRGB(25, 35, 75)' elseif R <= 160 then return 'Color3.fromRGB(35, 50, 100)' else return 'Color3.fromRGB(55, 75, 130)' end end return 'Color3.fromRGB(0, 55, 160)' end)
            code = code:gsub('fromRGB%((%d+)%s*,%s*(%d+)%s*,%s*(%d+)%)', function(r, g, b) r, g, b = tonumber(r), tonumber(g), tonumber(b) if r >= 200 and g >= 200 and b >= 200 then return string.format('fromRGB(%d, %d, %d)', r, g, b) end if math.abs(r-g) <= 15 and math.abs(g-b) <= 15 then if r <= 20 then return 'fromRGB(4, 6, 20)' elseif r <= 35 then return 'fromRGB(8, 12, 32)' elseif r <= 55 then return 'fromRGB(12, 18, 45)' elseif r <= 80 then return 'fromRGB(18, 25, 58)' elseif r <= 120 then return 'fromRGB(25, 35, 75)' elseif r <= 160 then return 'fromRGB(35, 50, 100)' else return 'fromRGB(55, 75, 130)' end end return 'fromRGB(0, 55, 160)' end)
            code = code:gsub('UDim2%.new%((%d+%.?%d*)%s*,%s*(%d+)%s*,%s*(%d+%.?%d*)%s*,%s*(%d+)%)', function(xs, xo, ys, yo) xo, yo = tonumber(xo), tonumber(yo) if xo > 150 and yo > 150 then return string.format('UDim2.new(0, %d, 0, %d)', math.floor(xo * 0.85), math.floor(yo * 0.7)) end return string.format('UDim2.new(%s, %d, %s, %d)', xs, xo, ys, yo) end)
            code = code:gsub('fromOffset%((%d+)%s*,%s*(%d+)%)', function(x, y) x, y = tonumber(x), tonumber(y) if x > 150 and y > 150 then return string.format('fromOffset(%d, %d)', math.floor(x * 0.85), math.floor(y * 0.7)) end return string.format('fromOffset(%d, %d)', x, y) end)
            local CoreGui = game:GetService("CoreGui") local PlayersService = game:GetService("Players") local before = {} for _, v in pairs(CoreGui:GetChildren()) do before[v] = true end
            local function isThemed(c) local r, g, b = c.R*255, c.G*255, c.B*255 return b > r+5 and r < 65 and g < 85 end
            local function isCloseButton(obj) local ok2,result=pcall(function() if not(obj:IsA("TextButton")or obj:IsA("ImageButton"))then return false end local text="" pcall(function()text=obj.Text end) if text=="X"or text=="x"or text=="✕"or text=="✖"or text=="✗"or text=="×"or text=="Close"or text=="close"then return true end local name=obj.Name:lower() if name:find("close")or name:find("exit")or name:find("destroy")or name:find("hide")then return true end return false end) return ok2 and result end
            local function isPlayerAvatar(obj) local ok2,result=pcall(function() if not(obj:IsA("ImageLabel")or obj:IsA("ImageButton"))then return false end local img=obj.Image or"" if img:find("rbxthumb://")or img:find("headshot")or img:find("avatar")or img:find("Thumbs")or img:find("Asset")then return true end local size=obj.AbsoluteSize if size.X<=50 and size.Y<=50 and size.X>10 then local parent=obj.Parent if parent then for _,sibling in pairs(parent:GetChildren())do if sibling:IsA("TextLabel")or sibling:IsA("TextButton")then local text="" pcall(function()text=sibling.Text end) for _,plr in pairs(PlayersService:GetPlayers())do if text==plr.Name or text==plr.DisplayName then return true end end end end end end return false end) return ok2 and result end
            local function isSpamButton(obj) local ok2,result=pcall(function() if not(obj:IsA("TextButton")or obj:IsA("ImageButton"))then return false end local text="" pcall(function()text=obj.Text:lower()end) local name=obj.Name:lower() if text:find("spam")or name:find("spam")then return true end return false end) return ok2 and result end
            local function isPlayerNameLabel(obj) local ok2,result=pcall(function() if not(obj:IsA("TextLabel")or obj:IsA("TextButton"))then return false end local text="" pcall(function()text=obj.Text end) if text==""then return false end for _,plr in pairs(PlayersService:GetPlayers())do if text==plr.Name or text==plr.DisplayName then return true end end return false end) return ok2 and result end
            local function fixImmediate(obj) pcall(function() if not obj:IsA("GuiObject")then return end if obj.BackgroundTransparency<0.9 then local bg=obj.BackgroundColor3 if not isThemed(bg)then local r,g,b=bg.R*255,bg.G*255,bg.B*255 if r>180 and g>180 and b>180 then obj.BackgroundColor3=Color3.fromRGB(12,18,45)elseif r>120 and g>120 and b>120 then obj.BackgroundColor3=Color3.fromRGB(18,25,58)elseif math.abs(r-g)<25 and math.abs(g-b)<25 and r>60 then obj.BackgroundColor3=Color3.fromRGB(18,25,58)end end end if obj:IsA("TextLabel")or obj:IsA("TextButton")or obj:IsA("TextBox")then if obj.Text then local t=obj.Text t=t:gsub('[Kk][Aa][Zz][Aa][Nn][Aa]%s*[Hh][Uu][Bb]','RezyAP')t=t:gsub('[Kk][Aa][Zz][Aa][Nn][Aa]','RezyAP')t=t:gsub('Rezy%s*Hub','RezyAP')t=t:gsub('Rezy Hub','RezyAP')obj.Text=t if t:find('RezyAP')then obj.TextColor3=Color3.fromRGB(0,80,200)end end local tc=obj.TextColor3 local r,g,b=tc.R*255,tc.G*255,tc.B*255 if r<50 and g<50 and b<50 then obj.TextColor3=Color3.fromRGB(200,210,235)end end if obj:IsA("ScrollingFrame")then pcall(function()obj.ScrollBarImageColor3=Color3.fromRGB(0,55,160)end)end if isCloseButton(obj)then obj.Visible=false obj.Active=false obj.Size=UDim2.new(0,0,0,0)end if isPlayerAvatar(obj)then obj.Visible=false obj.ImageTransparency=1 obj.BackgroundTransparency=1 obj.Size=UDim2.new(0,0,0,0)end if isPlayerNameLabel(obj)then obj.TextXAlignment=Enum.TextXAlignment.Left obj.Position=UDim2.new(0,2,0,0)obj.Size=UDim2.new(1,-60,1,0)obj.TextTruncate=Enum.TextTruncate.None obj.TextScaled=false end if isSpamButton(obj)then obj.BackgroundColor3=Color3.fromRGB(0,55,160)obj.BackgroundTransparency=0 obj.Size=UDim2.new(0,50,1,-4)obj.Position=UDim2.new(1,-52,0,2)pcall(function()obj.TextTransparency=1 obj.TextStrokeTransparency=1 end)pcall(function()if not obj:FindFirstChildOfClass("UICorner")then local cr=Instance.new("UICorner")cr.CornerRadius=UDim.new(0,8)cr.Parent=obj end end)end end)end
            local function hookInstance(obj) pcall(function() if obj:IsA("TextLabel")or obj:IsA("TextButton")or obj:IsA("TextBox")then obj:GetPropertyChangedSignal("Text"):Connect(function()pcall(function()local t=obj.Text if t:find('[Kk][Aa][Zz][Aa][Nn][Aa]')or t:find('Rezy%s*Hub')or t:find('Rezy Hub')then t=t:gsub('[Kk][Aa][Zz][Aa][Nn][Aa]%s*[Hh][Uu][Bb]','RezyAP')t=t:gsub('[Kk][Aa][Zz][Aa][Nn][Aa]','RezyAP')t=t:gsub('Rezy%s*Hub','RezyAP')t=t:gsub('Rezy Hub','RezyAP')obj.Text=t end if obj.Text:find('RezyAP')then obj.TextColor3=Color3.fromRGB(0,80,200)end if isSpamButton(obj)then obj.BackgroundColor3=Color3.fromRGB(0,55,160)obj.BackgroundTransparency=0 obj.Size=UDim2.new(0,50,1,-4)obj.Position=UDim2.new(1,-52,0,2)obj.TextTransparency=1 obj.TextStrokeTransparency=1 end if isPlayerNameLabel(obj)then obj.TextXAlignment=Enum.TextXAlignment.Left obj.Position=UDim2.new(0,2,0,0)obj.Size=UDim2.new(1,-60,1,0)obj.TextTruncate=Enum.TextTruncate.None end end)end)end if obj:IsA("GuiObject")then obj:GetPropertyChangedSignal("BackgroundColor3"):Connect(function()pcall(function()if isSpamButton(obj)then obj.BackgroundColor3=Color3.fromRGB(0,55,160)return end if obj.BackgroundTransparency<0.9 then local bg=obj.BackgroundColor3 if not isThemed(bg)then local r,g,b=bg.R*255,bg.G*255,bg.B*255 if r>180 and g>180 and b>180 then obj.BackgroundColor3=Color3.fromRGB(12,18,45)elseif r>120 and g>120 and b>120 then obj.BackgroundColor3=Color3.fromRGB(18,25,58)elseif math.abs(r-g)<25 and math.abs(g-b)<25 and r>60 then obj.BackgroundColor3=Color3.fromRGB(18,25,58)end end end end)end)end if obj:IsA("ImageLabel")or obj:IsA("ImageButton")then obj:GetPropertyChangedSignal("Image"):Connect(function()pcall(function()if isPlayerAvatar(obj)then obj.Visible=false obj.ImageTransparency=1 obj.BackgroundTransparency=1 obj.Size=UDim2.new(0,0,0,0)end end)end)end if isCloseButton(obj)then obj.Visible=false obj.Active=false obj.Size=UDim2.new(0,0,0,0)end end)end
            CoreGui.DescendantAdded:Connect(function(obj) fixImmediate(obj) hookInstance(obj) end)
            CoreGui.ChildAdded:Connect(function(gui) if not before[gui] and gui:IsA("ScreenGui")then pcall(function()gui.Name=gui.Name:gsub('[Kk][Aa][Zz][Aa][Nn][Aa]%s*[Hh][Uu][Bb]','RezyAP')gui.Name=gui.Name:gsub('[Kk][Aa][Zz][Aa][Nn][Aa]','RezyAP')gui.Name=gui.Name:gsub('Rezy%s*Hub','RezyAP')end)for _,obj in pairs(gui:GetDescendants())do fixImmediate(obj)hookInstance(obj)end gui.DescendantAdded:Connect(function(obj)fixImmediate(obj)hookInstance(obj)end)end end)
            loadstring(code)()
            task.delay(0.3, function() for _, gui in pairs(CoreGui:GetChildren()) do if not before[gui] and gui:IsA("ScreenGui") then pcall(function()gui.Name=gui.Name:gsub('[Kk][Aa][Zz][Aa][Nn][Aa]%s*[Hh][Uu][Bb]','RezyAP')gui.Name=gui.Name:gsub('[Kk][Aa][Zz][Aa][Nn][Aa]','RezyAP')gui.Name=gui.Name:gsub('Rezy%s*Hub','RezyAP')end)for _,obj in pairs(gui:GetDescendants())do fixImmediate(obj)end end end end)
        end)
        if not ok then warn("[RezyHub] Admin Spammer error: " .. tostring(err)) end
    end)
end

local function DisableAdminSpammer()
    -- Admin spammer hooks into CoreGui and can't be cleanly unhooked,
    -- but we mark it as inactive so it won't re-launch
    AdminSpammerActive = false
    -- Remove the spammer GUI from CoreGui if it exists
    pcall(function()
        local CoreGui = game:GetService("CoreGui")
        for _, gui in pairs(CoreGui:GetChildren()) do
            if gui.Name == "RezyAP" or (gui:IsA("ScreenGui") and gui.Name:find("RezyAP")) then
                gui:Destroy()
            end
        end
    end)
end

-- ============ OPTIMIZER ============
local function enableOptimizer()
    if optimizerActive then return end optimizerActive = true
    pcall(function() settings().Rendering.QualityLevel = Enum.QualityLevel.Level01 Lighting.GlobalShadows = false Lighting.Brightness = 0.5 Lighting.Contrast = 0.8 Lighting.Saturation = 0.6 Lighting.FogEnd = 9e9 Lighting.Ambient = Color3.fromRGB(40,40,60) Lighting.OutdoorAmbient = Color3.fromRGB(30,30,50) end)
    pcall(function() for _, obj in ipairs(workspace:GetDescendants()) do pcall(function() if obj:IsA("ParticleEmitter") or obj:IsA("Trail") or obj:IsA("Beam") then obj:Destroy() elseif obj:IsA("BasePart") then obj.CastShadow = false obj.Material = Enum.Material.Plastic if not obj.Anchored then local h,s,v = obj.Color:ToHSV() obj.Color = Color3.fromHSV(h,s,v*0.6) end end end) end end)
    xrayEnabled = true
    pcall(function() for _, obj in ipairs(workspace:GetDescendants()) do if obj:IsA("BasePart") and obj.Anchored and (obj.Name:lower():find("base") or (obj.Parent and obj.Parent.Name:lower():find("base"))) then originalTransparency[obj] = obj.LocalTransparencyModifier obj.LocalTransparencyModifier = 0.75 local h,s,v = obj.Color:ToHSV() obj.Color = Color3.fromHSV(h,s*0.8,v*0.5) end end end)
    local df = Instance.new("ColorCorrectionEffect") df.Contrast = 0.2 df.Brightness = -0.2 df.Saturation = 0.7 df.TintColor = Color3.fromRGB(100,100,150) df.Parent = Lighting _G.darkFilter = df
    local sky = Lighting:FindFirstChildOfClass("Sky") if sky then sky.StarCount = 5000 sky.CelestialBodiesShown = false for _,p in pairs({"SkyboxBk","SkyboxDn","SkyboxFt","SkyboxLf","SkyboxRt","SkyboxUp"}) do sky[p] = "rbxassetid://1534951537" end end
end

local function disableOptimizer()
    optimizerActive = false
    pcall(function() Lighting.Brightness = 2 Lighting.Contrast = 0 Lighting.Saturation = 0 Lighting.Ambient = Color3.fromRGB(127,127,127) Lighting.OutdoorAmbient = Color3.fromRGB(127,127,127) end)
    if _G.darkFilter then _G.darkFilter:Destroy() _G.darkFilter = nil end
    if xrayEnabled then for part,value in pairs(originalTransparency) do pcall(function() part.LocalTransparencyModifier = value end) end originalTransparency = {} xrayEnabled = false end
end

-- ============ TIMER ESP ============
local function IsFirstFloor(pos) return pos.Y < 10 end
local function FindBasePart(obj) local cur = obj.Parent while cur and cur ~= workspace do if cur:IsA("BasePart") then return cur end cur = cur.Parent end local sg = obj:FindFirstAncestorWhichIsA("SurfaceGui") if sg then if sg.Adornee and sg.Adornee:IsA("BasePart") then return sg.Adornee end if sg.Parent and sg.Parent:IsA("BasePart") then return sg.Parent end end local bb = obj:FindFirstAncestorWhichIsA("BillboardGui") if bb and bb.Adornee and bb.Adornee:IsA("BasePart") then return bb.Adornee end return nil end
local function IsValidBaseTimer(tl) local text = tl.Text if not text:match("%d+s") then return false, nil end local lt = text:lower() if lt:find("бесплатный") or lt:find("запуск") or lt:find("через") then return false, nil end if tl:FindFirstAncestorWhichIsA("ScreenGui") then return false, nil end local ab = tl:FindFirstAncestorWhichIsA("BillboardGui") if ab and ab.Name == "BaseTimerESP" then return false, nil end local bp = FindBasePart(tl) if not bp or not IsFirstFloor(bp.Position) then return false, nil end return true, bp end

local function Create3DTag(parentPart, origTL) local bbg = Instance.new("BillboardGui") bbg.Size = UDim2.new(0,100,0,50) bbg.Adornee = parentPart bbg.AlwaysOnTop = true bbg.ExtentsOffset = Vector3.new(0,3,0) bbg.Name = "BaseTimerESP" bbg.Parent = ScreenGui local txt = Instance.new("TextLabel",bbg) txt.Size = UDim2.new(1,0,1,0) txt.BackgroundTransparency = 1 txt.TextColor3 = Color3.new(1,1,1) txt.Font = Enum.Font.GothamBold txt.TextSize = 25 txt.Text = origTL.Text local s = Instance.new("UIStroke",txt) s.Thickness = 2 s.Color = Color3.new(0,0,0) local conn = origTL:GetPropertyChangedSignal("Text"):Connect(function() if not TimeEspActive then return end if origTL.Text:match("%d+s") then txt.Text = origTL.Text end end) TrackedTimerConnections[origTL] = conn return {Gui = bbg, Label = txt, Source = origTL} end
local function CleanupTimerESP() for _,tag in pairs(ActiveLabels) do if tag.Gui and tag.Gui.Parent then tag.Gui:Destroy() end end ActiveLabels = {} for _,conn in pairs(TrackedTimerConnections) do if conn then conn:Disconnect() end end TrackedTimerConnections = {} TimerDescendants = {} TimerScanIndex = 0 end

-- ============ PLAYER ESP ============
local function CreateHighlight(tp) if tp == player or not tp.Character then return nil end local hl = Instance.new("Highlight") hl.Name = "RezyESP" hl.FillColor = ESP_COLOR hl.FillTransparency = 0.65 hl.OutlineColor = ESP_COLOR hl.OutlineTransparency = 0.1 hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop hl.Adornee = tp.Character hl.Parent = tp.Character local head = tp.Character:FindFirstChild("Head") if head then local bbg = Instance.new("BillboardGui") bbg.Name = "RezyESP_Name" bbg.Size = UDim2.new(0,200,0,50) bbg.Adornee = head bbg.AlwaysOnTop = true bbg.ExtentsOffset = Vector3.new(0,2.5,0) bbg.Parent = ScreenGui local nl = Instance.new("TextLabel",bbg) nl.Size = UDim2.new(1,0,0.5,0) nl.BackgroundTransparency = 1 nl.TextColor3 = ESP_COLOR nl.Font = Enum.Font.GothamBold nl.TextSize = 14 nl.Text = tp.Name nl.TextStrokeTransparency = 0.3 nl.TextStrokeColor3 = Color3.new(0,0,0) local dl = Instance.new("TextLabel",bbg) dl.Name = "DistLabel" dl.Size = UDim2.new(1,0,0.5,0) dl.Position = UDim2.new(0,0,0.5,0) dl.BackgroundTransparency = 1 dl.TextColor3 = Color3.fromRGB(180,230,255) dl.Font = Enum.Font.GothamSemibold dl.TextSize = 11 dl.Text = "0m" dl.TextStrokeTransparency = 0.4 dl.TextStrokeColor3 = Color3.new(0,0,0) return {Highlight = hl, Billboard = bbg, Player = tp} end return {Highlight = hl, Billboard = nil, Player = tp} end
local function RemoveESP(tp) if PlayerEspObjects[tp] then local d = PlayerEspObjects[tp] if d.Highlight and d.Highlight.Parent then d.Highlight:Destroy() end if d.Billboard and d.Billboard.Parent then d.Billboard:Destroy() end PlayerEspObjects[tp] = nil end if tp.Character then local e = tp.Character:FindFirstChild("RezyESP") if e then e:Destroy() end end end
local function ApplyESPToPlayer(tp) if not PlayerEspActive or tp == player then return end RemoveESP(tp) if tp.Character then local d = CreateHighlight(tp) if d then PlayerEspObjects[tp] = d end end end
local function EnablePlayerESP() PlayerEspActive = true for _,p in ipairs(Players:GetPlayers()) do ApplyESPToPlayer(p) end if not _G.RezyESP_PlayerAdded then _G.RezyESP_PlayerAdded = Players.PlayerAdded:Connect(function(p) p.CharacterAdded:Connect(function() task.wait(0.5) if PlayerEspActive then ApplyESPToPlayer(p) end end) task.wait(0.5) if PlayerEspActive then ApplyESPToPlayer(p) end end) end if not _G.RezyESP_PlayerRemoving then _G.RezyESP_PlayerRemoving = Players.PlayerRemoving:Connect(function(p) RemoveESP(p) end) end for _,p in ipairs(Players:GetPlayers()) do if p ~= player and not _G["RezyESP_CharAdded_"..p.UserId] then _G["RezyESP_CharAdded_"..p.UserId] = p.CharacterAdded:Connect(function() task.wait(0.5) if PlayerEspActive then ApplyESPToPlayer(p) end end) end end end
local function DisablePlayerESP() PlayerEspActive = false for p,_ in pairs(PlayerEspObjects) do RemoveESP(p) end PlayerEspObjects = {} end

-- ============ BOOSTER ============
local function EnableBooster()
    if BoosterActive then return end BoosterActive = true
    if player.PlayerGui:FindFirstChild("MenuPro") then player.PlayerGui:FindFirstChild("MenuPro"):Destroy() end
    local UserInputService = UIS local NORMAL_GRAVITY = 196.2
    local Values = {BoostSpeed=SavedSettings.BoostSpeed,MenuOpen=true,BindKey=nil,GalaxyBindKey=nil,Gravity=SavedSettings.Gravity,HopPower=SavedSettings.HopPower,HopDelay=0.08}
    local Enabled = {SpeedBoost=false,GalaxyMode=false} local Connections = {} local waitingForBind,waitingForGalaxyBind = false,false local galaxyForce,galaxyAttach = nil,nil local spaceHeld = false local lastHop = 0 local originalJump = 50
    local function getMovementDirection() local mv = Vector3.new() local cam = workspace.CurrentCamera if UserInputService:IsKeyDown(Enum.KeyCode.W) then mv = mv + cam.CFrame.LookVector end if UserInputService:IsKeyDown(Enum.KeyCode.S) then mv = mv - cam.CFrame.LookVector end if UserInputService:IsKeyDown(Enum.KeyCode.A) then mv = mv - cam.CFrame.RightVector end if UserInputService:IsKeyDown(Enum.KeyCode.D) then mv = mv + cam.CFrame.RightVector end return Vector3.new(mv.X,0,mv.Z).Unit end
    local function startSpeedBoost() if Connections.speed then return end Connections.speed = RunService.Heartbeat:Connect(function() if not Enabled.SpeedBoost then return end pcall(function() local c = player.Character if not c then return end local h = c:FindFirstChild("HumanoidRootPart") if not h then return end local md = getMovementDirection() if md.Magnitude > 0.1 then h.AssemblyLinearVelocity = Vector3.new(md.X*Values.BoostSpeed,h.AssemblyLinearVelocity.Y,md.Z*Values.BoostSpeed) end end) end) end
    local function stopSpeedBoost() if Connections.speed then Connections.speed:Disconnect() Connections.speed = nil end end
    local function createGravityForce() local char = player.Character if not char then return end local hrp = char:FindFirstChild("HumanoidRootPart") if not hrp then return end if galaxyForce then galaxyForce:Destroy() end if galaxyAttach then galaxyAttach:Destroy() end galaxyAttach = Instance.new("Attachment") galaxyAttach.Parent = hrp galaxyForce = Instance.new("VectorForce") galaxyForce.Attachment0 = galaxyAttach galaxyForce.ApplyAtCenterOfMass = true galaxyForce.RelativeTo = Enum.ActuatorRelativeTo.World galaxyForce.Force = Vector3.new(0,0,0) galaxyForce.Parent = hrp end
    local function updateGravity() if not Enabled.GalaxyMode or not galaxyForce then return end local char = player.Character if not char then return end local mass = 0 for _,part in pairs(char:GetDescendants()) do if part:IsA("BasePart") then mass = mass + part:GetMass() end end galaxyForce.Force = Vector3.new(0,mass*(NORMAL_GRAVITY-NORMAL_GRAVITY*(Values.Gravity/100)),0) end
    local function setupJump() local char = player.Character if not char then return end local hum = char:FindFirstChildOfClass("Humanoid") if not hum then return end if Enabled.GalaxyMode then if originalJump == 50 then originalJump = hum.JumpPower end hum.JumpPower = originalJump * math.sqrt(Values.Gravity/100) else hum.JumpPower = originalJump end end
    local function miniHop() if not Enabled.GalaxyMode or not spaceHeld then return end local char = player.Character if not char then return end local hrp = char:FindFirstChild("HumanoidRootPart") local hum = char:FindFirstChildOfClass("Humanoid") if not hrp or not hum then return end if tick()-lastHop < Values.HopDelay then return end lastHop = tick() if hum.FloorMaterial == Enum.Material.Air then hrp.AssemblyLinearVelocity = Vector3.new(hrp.AssemblyLinearVelocity.X,Values.HopPower,hrp.AssemblyLinearVelocity.Z) end end
    local function enableGalaxy() Enabled.GalaxyMode = true createGravityForce() setupJump() end
    local function disableGalaxy() Enabled.GalaxyMode = false if galaxyForce then galaxyForce:Destroy() galaxyForce = nil end if galaxyAttach then galaxyAttach:Destroy() galaxyAttach = nil end setupJump() end
    local function saveJumpPower() local char = player.Character if not char then return end local hum = char:FindFirstChildOfClass("Humanoid") if hum then originalJump = hum.JumpPower end end
    local function makeCorner(p,r) local c = Instance.new("UICorner") c.CornerRadius = UDim.new(0,r or 2) c.Parent = p end
    local function makeGradient(p,rot) local g = Instance.new("UIGradient") g.Color = ColorSequence.new({ColorSequenceKeypoint.new(0,Color3.fromRGB(0,200,255)),ColorSequenceKeypoint.new(0.5,Color3.fromRGB(120,240,255)),ColorSequenceKeypoint.new(1,Color3.fromRGB(0,200,255))}) g.Transparency = NumberSequence.new({NumberSequenceKeypoint.new(0,1),NumberSequenceKeypoint.new(0.3,0),NumberSequenceKeypoint.new(0.7,0),NumberSequenceKeypoint.new(1,1)}) if rot then g.Rotation = rot end g.Parent = p end

    local screenGui = Instance.new("ScreenGui") screenGui.Name = "MenuPro" screenGui.ResetOnSpawn = false screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling screenGui.Parent = player:WaitForChild("PlayerGui") BoosterScreenGui = screenGui
    local mainFrame = Instance.new("Frame") mainFrame.Size = UDim2.new(0,250,0,310) mainFrame.Position = UDim2.new(0.5,-125,0.5,-155) mainFrame.BackgroundColor3 = Color3.fromRGB(15,15,25) mainFrame.BackgroundTransparency = 0.05 mainFrame.BorderSizePixel = 0 mainFrame.Active = true mainFrame.Draggable = true mainFrame.Parent = screenGui makeCorner(mainFrame,14)
    local mst = Instance.new("UIStroke") mst.Color = Color3.fromRGB(30,40,60) mst.Thickness = 2 mst.Transparency = 0.5 mst.Parent = mainFrame
    local bc = Instance.new("Frame") bc.Size = UDim2.new(1,8,1,8) bc.Position = UDim2.new(0,-4,0,-4) bc.BackgroundTransparency = 1 bc.ClipsDescendants = false bc.Parent = mainFrame
    local GL,GT2,CT2 = 60,3,3
    local function mkLine(parent,rot) local clip = Instance.new("Frame") clip.BackgroundTransparency = 1 clip.ClipsDescendants = true clip.Parent = parent local line = Instance.new("Frame") line.BackgroundColor3 = Color3.fromRGB(0,200,255) line.BorderSizePixel = 0 line.Parent = clip makeGradient(line,rot) makeCorner(line) return clip,line end
    local topClip,topLine2 = mkLine(bc) topClip.Size = UDim2.new(1,0,0,GT2) topClip.Position = UDim2.new(0,0,0,0) topLine2.Size = UDim2.new(0,GL,0,GT2) topLine2.Position = UDim2.new(0,-GL,0,0)
    local rightClip,rightLine2 = mkLine(bc,90) rightClip.Size = UDim2.new(0,GT2,1,0) rightClip.Position = UDim2.new(1,-GT2,0,0) rightLine2.Size = UDim2.new(0,GT2,0,GL) rightLine2.Position = UDim2.new(0,0,0,-GL)
    local bottomClip,bottomLine2 = mkLine(bc) bottomClip.Size = UDim2.new(1,0,0,GT2) bottomClip.Position = UDim2.new(0,0,1,-GT2) bottomLine2.Size = UDim2.new(0,GL,0,GT2) bottomLine2.Position = UDim2.new(1,0,0,0)
    local leftClip,leftLine2 = mkLine(bc,90) leftClip.Size = UDim2.new(0,GT2,1,0) leftClip.Position = UDim2.new(0,0,0,0) leftLine2.Size = UDim2.new(0,GT2,0,GL) leftLine2.Position = UDim2.new(0,0,1,0)
    task.spawn(function() while screenGui.Parent do local fw,fh = bc.AbsoluteSize.X,bc.AbsoluteSize.Y local stt = CT2/4 topLine2.Position = UDim2.new(0,-GL,0,0) TweenService:Create(topLine2,TweenInfo.new(stt,Enum.EasingStyle.Linear),{Position=UDim2.new(0,fw,0,0)}):Play() task.wait(stt) rightLine2.Position = UDim2.new(0,0,0,-GL) TweenService:Create(rightLine2,TweenInfo.new(stt,Enum.EasingStyle.Linear),{Position=UDim2.new(0,0,0,fh)}):Play() task.wait(stt) bottomLine2.Position = UDim2.new(0,fw,0,0) TweenService:Create(bottomLine2,TweenInfo.new(stt,Enum.EasingStyle.Linear),{Position=UDim2.new(0,-GL,0,0)}):Play() task.wait(stt) leftLine2.Position = UDim2.new(0,0,0,fh) TweenService:Create(leftLine2,TweenInfo.new(stt,Enum.EasingStyle.Linear),{Position=UDim2.new(0,0,0,-GL)}):Play() task.wait(stt) end end)

    local cfB = Instance.new("Frame") cfB.Size = UDim2.new(1,-20,1,-10) cfB.Position = UDim2.new(0,10,0,8) cfB.BackgroundTransparency = 1 cfB.Parent = mainFrame
    local tc = Instance.new("Frame") tc.Size = UDim2.new(1,0,0,34) tc.Position = UDim2.new(0,0,0,0) tc.BackgroundColor3 = Color3.fromRGB(20,22,35) tc.BorderSizePixel = 0 tc.Parent = cfB makeCorner(tc,10) Instance.new("UIStroke",tc).Color = Color3.fromRGB(40,50,70)
    local tl2 = Instance.new("TextLabel") tl2.Size = UDim2.new(0.45,0,1,0) tl2.Position = UDim2.new(0,10,0,0) tl2.BackgroundTransparency = 1 tl2.Text = "Speed Boost" tl2.TextColor3 = Color3.fromRGB(210,215,230) tl2.TextXAlignment = Enum.TextXAlignment.Left tl2.Font = Enum.Font.Gotham tl2.TextSize = 12 tl2.Parent = tc
    local tb2 = Instance.new("TextButton") tb2.Size = UDim2.new(0,40,0,20) tb2.Position = UDim2.new(1,-50,0.5,-10) tb2.BackgroundColor3 = Color3.fromRGB(50,50,60) tb2.Text = "" tb2.Parent = tc makeCorner(tb2,99)
    local tcr2 = Instance.new("Frame") tcr2.Size = UDim2.new(0,14,0,14) tcr2.Position = UDim2.new(0,3,0.5,-7) tcr2.BackgroundColor3 = Color3.fromRGB(150,150,160) tcr2.Parent = tb2 makeCorner(tcr2,99)
    local bb2 = Instance.new("TextButton") bb2.Size = UDim2.new(0,28,0,20) bb2.Position = UDim2.new(1,-84,0.5,-10) bb2.BackgroundColor3 = Color3.fromRGB(35,38,55) bb2.Text = "..." bb2.TextColor3 = Color3.fromRGB(180,190,210) bb2.Font = Enum.Font.GothamBold bb2.TextSize = 9 bb2.Parent = tc makeCorner(bb2,6)
    local bs2 = Instance.new("UIStroke") bs2.Color = Color3.fromRGB(0,140,200) bs2.Thickness = 1 bs2.Transparency = 0.5 bs2.Parent = bb2
    local sc2 = Instance.new("Frame") sc2.Size = UDim2.new(1,0,0,44) sc2.Position = UDim2.new(0,0,0,40) sc2.BackgroundColor3 = Color3.fromRGB(20,22,35) sc2.BorderSizePixel = 0 sc2.Parent = cfB makeCorner(sc2,10) Instance.new("UIStroke",sc2).Color = Color3.fromRGB(40,50,70)
    local sl2 = Instance.new("TextLabel") sl2.Size = UDim2.new(0.6,0,0,18) sl2.Position = UDim2.new(0,10,0,2) sl2.BackgroundTransparency = 1 sl2.Text = "Speed" sl2.TextColor3 = Color3.fromRGB(210,215,230) sl2.TextXAlignment = Enum.TextXAlignment.Left sl2.Font = Enum.Font.Gotham sl2.TextSize = 11 sl2.Parent = sc2
    local svl2 = Instance.new("TextLabel") svl2.Size = UDim2.new(0.4,-10,0,18) svl2.Position = UDim2.new(0.6,0,0,2) svl2.BackgroundTransparency = 1 svl2.Text = tostring(Values.BoostSpeed) svl2.TextColor3 = Color3.fromRGB(0,200,255) svl2.TextXAlignment = Enum.TextXAlignment.Right svl2.Font = Enum.Font.GothamBold svl2.TextSize = 11 svl2.Parent = sc2
    local st2 = Instance.new("Frame") st2.Size = UDim2.new(1,-20,0,6) st2.Position = UDim2.new(0,10,0,26) st2.BackgroundColor3 = Color3.fromRGB(35,38,55) st2.BorderSizePixel = 0 st2.Parent = sc2 makeCorner(st2,99)
    local sf2 = Instance.new("Frame") sf2.Size = UDim2.new(Values.BoostSpeed/50,0,1,0) sf2.BackgroundColor3 = Color3.fromRGB(0,180,255) sf2.BorderSizePixel = 0 sf2.Parent = st2 makeCorner(sf2,99) Instance.new("UIGradient",sf2).Color = ColorSequence.new({ColorSequenceKeypoint.new(0,Color3.fromRGB(0,120,255)),ColorSequenceKeypoint.new(1,Color3.fromRGB(0,220,255))})
    local sh2 = Instance.new("TextButton") sh2.Size = UDim2.new(1,0,0,18) sh2.Position = UDim2.new(0,0,0,-6) sh2.BackgroundTransparency = 1 sh2.Text = "" sh2.Parent = st2
    local sk2 = Instance.new("Frame") sk2.Size = UDim2.new(0,12,0,12) sk2.Position = UDim2.new(Values.BoostSpeed/50,-6,0.5,-6) sk2.BackgroundColor3 = Color3.fromRGB(255,255,255) sk2.ZIndex = 3 sk2.Parent = st2 makeCorner(sk2,99) Instance.new("UIStroke",sk2).Color = Color3.fromRGB(0,180,255) sk2:FindFirstChildOfClass("UIStroke").Thickness = 2
    local dv2 = Instance.new("Frame") dv2.Size = UDim2.new(0.9,0,0,1) dv2.Position = UDim2.new(0.05,0,0,92) dv2.BackgroundColor3 = Color3.fromRGB(40,50,70) dv2.BackgroundTransparency = 0.5 dv2.BorderSizePixel = 0 dv2.Parent = cfB
    local gtc2 = Instance.new("Frame") gtc2.Size = UDim2.new(1,0,0,34) gtc2.Position = UDim2.new(0,0,0,100) gtc2.BackgroundColor3 = Color3.fromRGB(20,22,35) gtc2.BorderSizePixel = 0 gtc2.Parent = cfB makeCorner(gtc2,10) Instance.new("UIStroke",gtc2).Color = Color3.fromRGB(40,50,70)
    local gl2 = Instance.new("TextLabel") gl2.Size = UDim2.new(0.45,0,1,0) gl2.Position = UDim2.new(0,10,0,0) gl2.BackgroundTransparency = 1 gl2.Text = "Galaxy Mode" gl2.TextColor3 = Color3.fromRGB(210,215,230) gl2.TextXAlignment = Enum.TextXAlignment.Left gl2.Font = Enum.Font.Gotham gl2.TextSize = 12 gl2.Parent = gtc2
    local gtb2 = Instance.new("TextButton") gtb2.Size = UDim2.new(0,40,0,20) gtb2.Position = UDim2.new(1,-50,0.5,-10) gtb2.BackgroundColor3 = Color3.fromRGB(50,50,60) gtb2.Text = "" gtb2.Parent = gtc2 makeCorner(gtb2,99)
    local gc2 = Instance.new("Frame") gc2.Size = UDim2.new(0,14,0,14) gc2.Position = UDim2.new(0,3,0.5,-7) gc2.BackgroundColor3 = Color3.fromRGB(150,150,160) gc2.Parent = gtb2 makeCorner(gc2,99)
    local gbb2 = Instance.new("TextButton") gbb2.Size = UDim2.new(0,28,0,20) gbb2.Position = UDim2.new(1,-84,0.5,-10) gbb2.BackgroundColor3 = Color3.fromRGB(35,38,55) gbb2.Text = "..." gbb2.TextColor3 = Color3.fromRGB(180,190,210) gbb2.Font = Enum.Font.GothamBold gbb2.TextSize = 9 gbb2.Parent = gtc2 makeCorner(gbb2,6)
    local gbs2 = Instance.new("UIStroke") gbs2.Color = Color3.fromRGB(0,140,200) gbs2.Thickness = 1 gbs2.Transparency = 0.5 gbs2.Parent = gbb2
    local grc2 = Instance.new("Frame") grc2.Size = UDim2.new(1,0,0,44) grc2.Position = UDim2.new(0,0,0,140) grc2.BackgroundColor3 = Color3.fromRGB(20,22,35) grc2.BorderSizePixel = 0 grc2.Parent = cfB makeCorner(grc2,10) Instance.new("UIStroke",grc2).Color = Color3.fromRGB(40,50,70)
    local grl2 = Instance.new("TextLabel") grl2.Size = UDim2.new(0.6,0,0,18) grl2.Position = UDim2.new(0,10,0,2) grl2.BackgroundTransparency = 1 grl2.Text = "Gravity" grl2.TextColor3 = Color3.fromRGB(210,215,230) grl2.TextXAlignment = Enum.TextXAlignment.Left grl2.Font = Enum.Font.Gotham grl2.TextSize = 11 grl2.Parent = grc2
    local grvl2 = Instance.new("TextLabel") grvl2.Size = UDim2.new(0.4,-10,0,18) grvl2.Position = UDim2.new(0.6,0,0,2) grvl2.BackgroundTransparency = 1 grvl2.Text = Values.Gravity.."%" grvl2.TextColor3 = Color3.fromRGB(100,170,255) grvl2.TextXAlignment = Enum.TextXAlignment.Right grvl2.Font = Enum.Font.GothamBold grvl2.TextSize = 11 grvl2.Parent = grc2
    local grt2 = Instance.new("Frame") grt2.Size = UDim2.new(1,-20,0,6) grt2.Position = UDim2.new(0,10,0,26) grt2.BackgroundColor3 = Color3.fromRGB(35,38,55) grt2.BorderSizePixel = 0 grt2.Parent = grc2 makeCorner(grt2,99)
    local grf2 = Instance.new("Frame") grf2.Size = UDim2.new((Values.Gravity-25)/105,0,1,0) grf2.BackgroundColor3 = Color3.fromRGB(60,130,255) grf2.BorderSizePixel = 0 grf2.Parent = grt2 makeCorner(grf2,99) Instance.new("UIGradient",grf2).Color = ColorSequence.new({ColorSequenceKeypoint.new(0,Color3.fromRGB(40,100,255)),ColorSequenceKeypoint.new(1,Color3.fromRGB(100,180,255))})
    local grh2 = Instance.new("TextButton") grh2.Size = UDim2.new(1,0,0,18) grh2.Position = UDim2.new(0,0,0,-6) grh2.BackgroundTransparency = 1 grh2.Text = "" grh2.Parent = grt2
    local grk2 = Instance.new("Frame") grk2.Size = UDim2.new(0,12,0,12) grk2.Position = UDim2.new((Values.Gravity-25)/105,-6,0.5,-6) grk2.BackgroundColor3 = Color3.fromRGB(255,255,255) grk2.ZIndex = 3 grk2.Parent = grt2 makeCorner(grk2,99) Instance.new("UIStroke",grk2).Color = Color3.fromRGB(60,130,255) grk2:FindFirstChildOfClass("UIStroke").Thickness = 2
    local hc2 = Instance.new("Frame") hc2.Size = UDim2.new(1,0,0,44) hc2.Position = UDim2.new(0,0,0,190) hc2.BackgroundColor3 = Color3.fromRGB(20,22,35) hc2.BorderSizePixel = 0 hc2.Parent = cfB makeCorner(hc2,10) Instance.new("UIStroke",hc2).Color = Color3.fromRGB(40,50,70)
    local hl2 = Instance.new("TextLabel") hl2.Size = UDim2.new(0.6,0,0,18) hl2.Position = UDim2.new(0,10,0,2) hl2.BackgroundTransparency = 1 hl2.Text = "Hop Power" hl2.TextColor3 = Color3.fromRGB(210,215,230) hl2.TextXAlignment = Enum.TextXAlignment.Left hl2.Font = Enum.Font.Gotham hl2.TextSize = 11 hl2.Parent = hc2
    local hvl2 = Instance.new("TextLabel") hvl2.Size = UDim2.new(0.4,-10,0,18) hvl2.Position = UDim2.new(0.6,0,0,2) hvl2.BackgroundTransparency = 1 hvl2.Text = tostring(Values.HopPower) hvl2.TextColor3 = Color3.fromRGB(100,170,255) hvl2.TextXAlignment = Enum.TextXAlignment.Right hvl2.Font = Enum.Font.GothamBold hvl2.TextSize = 11 hvl2.Parent = hc2
    local ht2 = Instance.new("Frame") ht2.Size = UDim2.new(1,-20,0,6) ht2.Position = UDim2.new(0,10,0,26) ht2.BackgroundColor3 = Color3.fromRGB(35,38,55) ht2.BorderSizePixel = 0 ht2.Parent = hc2 makeCorner(ht2,99)
    local hf2 = Instance.new("Frame") hf2.Size = UDim2.new((Values.HopPower-10)/70,0,1,0) hf2.BackgroundColor3 = Color3.fromRGB(60,130,255) hf2.BorderSizePixel = 0 hf2.Parent = ht2 makeCorner(hf2,99) Instance.new("UIGradient",hf2).Color = ColorSequence.new({ColorSequenceKeypoint.new(0,Color3.fromRGB(40,100,255)),ColorSequenceKeypoint.new(1,Color3.fromRGB(100,180,255))})
    local hh2 = Instance.new("TextButton") hh2.Size = UDim2.new(1,0,0,18) hh2.Position = UDim2.new(0,0,0,-6) hh2.BackgroundTransparency = 1 hh2.Text = "" hh2.Parent = ht2
    local hk2 = Instance.new("Frame") hk2.Size = UDim2.new(0,12,0,12) hk2.Position = UDim2.new((Values.HopPower-10)/70,-6,0.5,-6) hk2.BackgroundColor3 = Color3.fromRGB(255,255,255) hk2.ZIndex = 3 hk2.Parent = ht2 makeCorner(hk2,99) Instance.new("UIStroke",hk2).Color = Color3.fromRGB(60,130,255) hk2:FindFirstChildOfClass("UIStroke").Thickness = 2
    local sr2 = Instance.new("Frame") sr2.Size = UDim2.new(1,0,0,26) sr2.Position = UDim2.new(0,0,0,242) sr2.BackgroundColor3 = Color3.fromRGB(20,22,35) sr2.BorderSizePixel = 0 sr2.Parent = cfB makeCorner(sr2,10) Instance.new("UIStroke",sr2).Color = Color3.fromRGB(40,50,70)
    local sd2 = Instance.new("Frame") sd2.Size = UDim2.new(0,7,0,7) sd2.Position = UDim2.new(0,8,0.5,-3) sd2.BackgroundColor3 = Color3.fromRGB(255,80,80) sd2.Parent = sr2 makeCorner(sd2,99)
    local ss2 = Instance.new("TextLabel") ss2.Size = UDim2.new(0.4,-20,1,0) ss2.Position = UDim2.new(0,20,0,0) ss2.BackgroundTransparency = 1 ss2.Text = "Speed: Off" ss2.TextColor3 = Color3.fromRGB(255,100,100) ss2.TextXAlignment = Enum.TextXAlignment.Left ss2.Font = Enum.Font.Gotham ss2.TextSize = 10 ss2.Parent = sr2
    local gd2 = Instance.new("Frame") gd2.Size = UDim2.new(0,7,0,7) gd2.Position = UDim2.new(0.5,5,0.5,-3) gd2.BackgroundColor3 = Color3.fromRGB(255,80,80) gd2.Parent = sr2 makeCorner(gd2,99)
    local gs2 = Instance.new("TextLabel") gs2.Size = UDim2.new(0.5,-20,1,0) gs2.Position = UDim2.new(0.5,17,0,0) gs2.BackgroundTransparency = 1 gs2.Text = "Galaxy: Off" gs2.TextColor3 = Color3.fromRGB(255,100,100) gs2.TextXAlignment = Enum.TextXAlignment.Left gs2.Font = Enum.Font.Gotham gs2.TextSize = 10 gs2.Parent = sr2
    local hint2 = Instance.new("TextLabel") hint2.Size = UDim2.new(1,0,0,18) hint2.Position = UDim2.new(0,0,0,274) hint2.BackgroundTransparency = 1 hint2.Text = "RightShift - hide menu" hint2.TextColor3 = Color3.fromRGB(80,80,100) hint2.Font = Enum.Font.Gotham hint2.TextSize = 9 hint2.Parent = cfB

    local function tsbI() Enabled.SpeedBoost = not Enabled.SpeedBoost SavedSettings.SpeedBoost = Enabled.SpeedBoost SaveSettings() if Enabled.SpeedBoost then TweenService:Create(tb2,TweenInfo.new(0.3,Enum.EasingStyle.Quart),{BackgroundColor3=Color3.fromRGB(0,160,255)}):Play() TweenService:Create(tcr2,TweenInfo.new(0.3,Enum.EasingStyle.Quart),{Position=UDim2.new(1,-17,0.5,-7),BackgroundColor3=Color3.fromRGB(255,255,255)}):Play() sd2.BackgroundColor3 = Color3.fromRGB(80,255,120) ss2.Text = "Speed: On" ss2.TextColor3 = Color3.fromRGB(80,255,120) startSpeedBoost() else TweenService:Create(tb2,TweenInfo.new(0.3,Enum.EasingStyle.Quart),{BackgroundColor3=Color3.fromRGB(50,50,60)}):Play() TweenService:Create(tcr2,TweenInfo.new(0.3,Enum.EasingStyle.Quart),{Position=UDim2.new(0,3,0.5,-7),BackgroundColor3=Color3.fromRGB(150,150,160)}):Play() sd2.BackgroundColor3 = Color3.fromRGB(255,80,80) ss2.Text = "Speed: Off" ss2.TextColor3 = Color3.fromRGB(255,100,100) stopSpeedBoost() end end
    local function tgmI() if Enabled.GalaxyMode then disableGalaxy() else enableGalaxy() end SavedSettings.GalaxyMode = Enabled.GalaxyMode SaveSettings() if Enabled.GalaxyMode then TweenService:Create(gtb2,TweenInfo.new(0.3,Enum.EasingStyle.Quart),{BackgroundColor3=Color3.fromRGB(60,130,255)}):Play() TweenService:Create(gc2,TweenInfo.new(0.3,Enum.EasingStyle.Quart),{Position=UDim2.new(1,-17,0.5,-7),BackgroundColor3=Color3.fromRGB(255,255,255)}):Play() gd2.BackgroundColor3 = Color3.fromRGB(80,255,120) gs2.Text = "Galaxy: On" gs2.TextColor3 = Color3.fromRGB(80,255,120) else TweenService:Create(gtb2,TweenInfo.new(0.3,Enum.EasingStyle.Quart),{BackgroundColor3=Color3.fromRGB(50,50,60)}):Play() TweenService:Create(gc2,TweenInfo.new(0.3,Enum.EasingStyle.Quart),{Position=UDim2.new(0,3,0.5,-7),BackgroundColor3=Color3.fromRGB(150,150,160)}):Play() gd2.BackgroundColor3 = Color3.fromRGB(255,80,80) gs2.Text = "Galaxy: Off" gs2.TextColor3 = Color3.fromRGB(255,100,100) end end

    tb2.MouseButton1Click:Connect(tsbI) gtb2.MouseButton1Click:Connect(tgmI)
    bb2.MouseButton1Click:Connect(function() if waitingForBind or waitingForGalaxyBind then return end waitingForBind = true bb2.Text = "?" TweenService:Create(bs2,TweenInfo.new(0.2),{Color=Color3.fromRGB(0,220,255),Transparency=0}):Play() end)
    gbb2.MouseButton1Click:Connect(function() if waitingForBind or waitingForGalaxyBind then return end waitingForGalaxyBind = true gbb2.Text = "?" TweenService:Create(gbs2,TweenInfo.new(0.2),{Color=Color3.fromRGB(0,220,255),Transparency=0}):Play() end)

    local dS,dG,dH = false,false,false
    local function uS(x) local p=math.clamp((x-st2.AbsolutePosition.X)/st2.AbsoluteSize.X,0,1) Values.BoostSpeed=math.floor(p*50) sf2.Size=UDim2.new(p,0,1,0) sk2.Position=UDim2.new(p,-6,0.5,-6) svl2.Text=tostring(Values.BoostSpeed) SavedSettings.BoostSpeed=Values.BoostSpeed SaveSettings() end
    local function uG(x) local p=math.clamp((x-grt2.AbsolutePosition.X)/grt2.AbsoluteSize.X,0,1) Values.Gravity=math.floor(25+(p*105)) grf2.Size=UDim2.new(p,0,1,0) grk2.Position=UDim2.new(p,-6,0.5,-6) grvl2.Text=Values.Gravity.."%" if Enabled.GalaxyMode then updateGravity() setupJump() end SavedSettings.Gravity=Values.Gravity SaveSettings() end
    local function uH(x) local p=math.clamp((x-ht2.AbsolutePosition.X)/ht2.AbsoluteSize.X,0,1) Values.HopPower=math.floor(10+(p*70)) hf2.Size=UDim2.new(p,0,1,0) hk2.Position=UDim2.new(p,-6,0.5,-6) hvl2.Text=tostring(Values.HopPower) SavedSettings.HopPower=Values.HopPower SaveSettings() end

    sh2.MouseButton1Down:Connect(function() dS=true uS(UserInputService:GetMouseLocation().X) end)
    grh2.MouseButton1Down:Connect(function() dG=true uG(UserInputService:GetMouseLocation().X) end)
    hh2.MouseButton1Down:Connect(function() dH=true uH(UserInputService:GetMouseLocation().X) end)

    local c1 = UserInputService.InputEnded:Connect(function(i) if i.UserInputType == Enum.UserInputType.MouseButton1 then dS=false dG=false dH=false end if i.KeyCode == Enum.KeyCode.Space then spaceHeld = false end end) table.insert(BoosterConnections,c1)
    local c2 = UserInputService.InputChanged:Connect(function(i) if i.UserInputType == Enum.UserInputType.MouseMovement then local mx = UserInputService:GetMouseLocation().X if dS then uS(mx) end if dG then uG(mx) end if dH then uH(mx) end end end) table.insert(BoosterConnections,c2)
    local c3 = UserInputService.InputBegan:Connect(function(i,gpe) if waitingForBind then if i.UserInputType == Enum.UserInputType.Keyboard then Values.BindKey = i.KeyCode bb2.Text = string.upper(string.sub(i.KeyCode.Name,1,3)) waitingForBind = false TweenService:Create(bs2,TweenInfo.new(0.2),{Color=Color3.fromRGB(0,200,100),Transparency=0.3}):Play() task.delay(0.5,function() TweenService:Create(bs2,TweenInfo.new(0.3),{Color=Color3.fromRGB(0,140,200),Transparency=0.5}):Play() end) end return end if waitingForGalaxyBind then if i.UserInputType == Enum.UserInputType.Keyboard then Values.GalaxyBindKey = i.KeyCode gbb2.Text = string.upper(string.sub(i.KeyCode.Name,1,3)) waitingForGalaxyBind = false TweenService:Create(gbs2,TweenInfo.new(0.2),{Color=Color3.fromRGB(0,200,100),Transparency=0.3}):Play() task.delay(0.5,function() TweenService:Create(gbs2,TweenInfo.new(0.3),{Color=Color3.fromRGB(0,140,200),Transparency=0.5}):Play() end) end return end if gpe then return end if Values.BindKey and i.KeyCode == Values.BindKey then tsbI() end if Values.GalaxyBindKey and i.KeyCode == Values.GalaxyBindKey then tgmI() end if i.KeyCode == Enum.KeyCode.Space then spaceHeld = true end if i.KeyCode == Enum.KeyCode.RightShift then Values.MenuOpen = not Values.MenuOpen mainFrame.Visible = Values.MenuOpen end end) table.insert(BoosterConnections,c3)
    local c4 = RunService.Heartbeat:Connect(function() if Enabled.GalaxyMode then updateGravity() miniHop() end end) table.insert(BoosterConnections,c4)
    saveJumpPower()
    local c5 = player.CharacterAdded:Connect(function() task.wait(1) saveJumpPower() if Enabled.GalaxyMode then createGravityForce() setupJump() end end) table.insert(BoosterConnections,c5)
    task.spawn(function() while screenGui and screenGui.Parent do if Enabled.SpeedBoost then TweenService:Create(sd2,TweenInfo.new(0.8,Enum.EasingStyle.Sine),{BackgroundTransparency=0.5}):Play() task.wait(0.8) TweenService:Create(sd2,TweenInfo.new(0.8,Enum.EasingStyle.Sine),{BackgroundTransparency=0}):Play() task.wait(0.8) elseif Enabled.GalaxyMode then TweenService:Create(gd2,TweenInfo.new(0.8,Enum.EasingStyle.Sine),{BackgroundTransparency=0.5}):Play() task.wait(0.8) TweenService:Create(gd2,TweenInfo.new(0.8,Enum.EasingStyle.Sine),{BackgroundTransparency=0}):Play() task.wait(0.8) else task.wait(0.5) end end end)
    BoosterConnections._stopSpeed = stopSpeedBoost BoosterConnections._disableGalaxy = disableGalaxy
    if SavedSettings.SpeedBoost then task.defer(tsbI) end
    if SavedSettings.GalaxyMode then task.defer(tgmI) end
end

local function DisableBooster()
    if not BoosterActive then return end BoosterActive = false
    if BoosterConnections._stopSpeed then BoosterConnections._stopSpeed() end
    if BoosterConnections._disableGalaxy then BoosterConnections._disableGalaxy() end
    for i,conn in ipairs(BoosterConnections) do if typeof(conn) == "RBXScriptConnection" then conn:Disconnect() end end BoosterConnections = {}
    if BoosterScreenGui and BoosterScreenGui.Parent then BoosterScreenGui:Destroy() BoosterScreenGui = nil end
    if player.PlayerGui:FindFirstChild("MenuPro") then player.PlayerGui:FindFirstChild("MenuPro"):Destroy() end
end

-- ============ UI ============
local topBar = Instance.new("Frame") topBar.Name = "TopBar" topBar.Size = UDim2.new(0,420,0,38) topBar.Position = UDim2.new(0.5,-210,0,6) topBar.BackgroundColor3 = C.bar topBar.BorderSizePixel = 0 topBar.ZIndex = 30 topBar.Parent = ScreenGui corner(topBar,12) stroke(topBar,C.accent,1.8,0.15)

-- ============ TOP BAR ANIMATED BORDER ============
local tbBC = Instance.new("Frame") tbBC.Size = UDim2.new(1,6,1,6) tbBC.Position = UDim2.new(0,-3,0,-3) tbBC.BackgroundTransparency = 1 tbBC.ClipsDescendants = false tbBC.ZIndex = 31 tbBC.Parent = topBar
local tbGT,tbGL = 2,50
local function mkBarLine(parent, rot) local clip = Instance.new("Frame") clip.BackgroundTransparency = 1 clip.ClipsDescendants = true clip.ZIndex = 31 clip.Parent = parent local line = Instance.new("Frame") line.BackgroundColor3 = C.accentGlow line.BackgroundTransparency = 0.3 line.BorderSizePixel = 0 line.ZIndex = 31 line.Parent = clip corner(line, 1) local g = Instance.new("UIGradient") g.Color = ColorSequence.new({ColorSequenceKeypoint.new(0,C.accentGlow),ColorSequenceKeypoint.new(0.5,Color3.fromRGB(120,200,255)),ColorSequenceKeypoint.new(1,C.accentGlow)}) g.Transparency = NumberSequence.new({NumberSequenceKeypoint.new(0,1),NumberSequenceKeypoint.new(0.3,0),NumberSequenceKeypoint.new(0.7,0),NumberSequenceKeypoint.new(1,1)}) if rot then g.Rotation = rot end g.Parent = line return clip, line end
local tbTC, tbTL = mkBarLine(tbBC) tbTC.Size = UDim2.new(1,0,0,tbGT) tbTC.Position = UDim2.new(0,0,0,0) tbTL.Size = UDim2.new(0,tbGL,0,tbGT)
local tbRC, tbRL = mkBarLine(tbBC, 90) tbRC.Size = UDim2.new(0,tbGT,1,0) tbRC.Position = UDim2.new(1,-tbGT,0,0) tbRL.Size = UDim2.new(0,tbGT,0,tbGL)
local tbBoC, tbBoL = mkBarLine(tbBC) tbBoC.Size = UDim2.new(1,0,0,tbGT) tbBoC.Position = UDim2.new(0,0,1,-tbGT) tbBoL.Size = UDim2.new(0,tbGL,0,tbGT)
local tbLC, tbLL = mkBarLine(tbBC, 90) tbLC.Size = UDim2.new(0,tbGT,1,0) tbLC.Position = UDim2.new(0,0,0,0) tbLL.Size = UDim2.new(0,tbGT,0,tbGL)
task.spawn(function() while ScreenGui and ScreenGui.Parent do local fw,fh = tbBC.AbsoluteSize.X,tbBC.AbsoluteSize.Y local spd = 0.7 tbTL.Position = UDim2.new(0,-tbGL,0,0) TweenService:Create(tbTL,TweenInfo.new(spd,Enum.EasingStyle.Linear),{Position=UDim2.new(0,fw,0,0)}):Play() task.wait(spd) tbRL.Position = UDim2.new(0,0,0,-tbGL) TweenService:Create(tbRL,TweenInfo.new(spd*0.4,Enum.EasingStyle.Linear),{Position=UDim2.new(0,0,0,fh)}):Play() task.wait(spd*0.4) tbBoL.Position = UDim2.new(0,fw,0,0) TweenService:Create(tbBoL,TweenInfo.new(spd,Enum.EasingStyle.Linear),{Position=UDim2.new(0,-tbGL,0,0)}):Play() task.wait(spd) tbLL.Position = UDim2.new(0,0,0,fh) TweenService:Create(tbLL,TweenInfo.new(spd*0.4,Enum.EasingStyle.Linear),{Position=UDim2.new(0,0,0,-tbGL)}):Play() task.wait(spd*0.4) end end)

local titleLabel = Instance.new("TextLabel") titleLabel.Size = UDim2.new(0,100,0,20) titleLabel.Position = UDim2.new(0,14,0,1) titleLabel.BackgroundTransparency = 1 titleLabel.Text = "Rezy Hub" titleLabel.TextColor3 = C.accent titleLabel.TextSize = 16 titleLabel.Font = Enum.Font.GothamBold titleLabel.TextXAlignment = Enum.TextXAlignment.Left titleLabel.ZIndex = 32 titleLabel.Parent = topBar
local subLabel = Instance.new("TextLabel") subLabel.Size = UDim2.new(0,180,0,13) subLabel.Position = UDim2.new(0,14,0,22) subLabel.BackgroundTransparency = 1 subLabel.Text = "by https://t.me/liksi04" subLabel.TextColor3 = C.textDim subLabel.TextSize = 9 subLabel.Font = Enum.Font.Gotham subLabel.TextXAlignment = Enum.TextXAlignment.Left subLabel.ZIndex = 32 subLabel.Parent = topBar
local fpsLabel = Instance.new("TextLabel") fpsLabel.Size = UDim2.new(0,65,0,38) fpsLabel.Position = UDim2.new(1,-170,0,0) fpsLabel.BackgroundTransparency = 1 fpsLabel.Text = "FPS: --" fpsLabel.TextColor3 = C.accentGlow fpsLabel.TextSize = 11 fpsLabel.Font = Enum.Font.GothamBold fpsLabel.TextXAlignment = Enum.TextXAlignment.Right fpsLabel.ZIndex = 32 fpsLabel.Parent = topBar
local sep1 = Instance.new("Frame") sep1.Size = UDim2.new(0,1,0,16) sep1.Position = UDim2.new(1,-100,0.5,-8) sep1.BackgroundColor3 = C.borderDim sep1.BackgroundTransparency = 0.5 sep1.BorderSizePixel = 0 sep1.ZIndex = 32 sep1.Parent = topBar
local pingLabel = Instance.new("TextLabel") pingLabel.Size = UDim2.new(0,65,0,38) pingLabel.Position = UDim2.new(1,-96,0,0) pingLabel.BackgroundTransparency = 1 pingLabel.Text = "-- ms" pingLabel.TextColor3 = C.accentGlow pingLabel.TextSize = 11 pingLabel.Font = Enum.Font.GothamBold pingLabel.TextXAlignment = Enum.TextXAlignment.Right pingLabel.ZIndex = 32 pingLabel.Parent = topBar
local arrow = Instance.new("TextLabel") arrow.Size = UDim2.new(0,22,0,38) arrow.Position = UDim2.new(1,-26,0,0) arrow.BackgroundTransparency = 1 arrow.Text = "v" arrow.TextColor3 = C.accent arrow.TextSize = 13 arrow.Font = Enum.Font.GothamBold arrow.ZIndex = 32 arrow.Parent = topBar
local topBarBtn = Instance.new("TextButton") topBarBtn.Size = UDim2.new(1,0,1,0) topBarBtn.BackgroundTransparency = 1 topBarBtn.Text = "" topBarBtn.ZIndex = 35 topBarBtn.Parent = topBar

local menuFrame = Instance.new("Frame") menuFrame.Name = "MenuFrame" menuFrame.Size = UDim2.new(0,520,0,390) menuFrame.Position = UDim2.new(0.5,-260,0.5,-195) menuFrame.BackgroundColor3 = C.bg menuFrame.BorderSizePixel = 0 menuFrame.Visible = false menuFrame.ZIndex = 10 menuFrame.Parent = ScreenGui corner(menuFrame,14) stroke(menuFrame,C.accent,1.8,0.15)
local menuClip = Instance.new("Frame") menuClip.Size = UDim2.new(1,0,1,0) menuClip.BackgroundTransparency = 1 menuClip.ClipsDescendants = true menuClip.ZIndex = 10 menuClip.Parent = menuFrame
local menuTitleBar = Instance.new("Frame") menuTitleBar.Size = UDim2.new(1,0,0,34) menuTitleBar.BackgroundColor3 = C.menuTitle menuTitleBar.BorderSizePixel = 0 menuTitleBar.ZIndex = 18 menuTitleBar.Parent = menuClip corner(menuTitleBar,14)
local tbFix = Instance.new("Frame") tbFix.Size = UDim2.new(1,0,0,14) tbFix.Position = UDim2.new(0,0,1,-14) tbFix.BackgroundColor3 = C.menuTitle tbFix.BorderSizePixel = 0 tbFix.ZIndex = 18 tbFix.Parent = menuTitleBar
local menuTitleLabel = Instance.new("TextLabel") menuTitleLabel.Size = UDim2.new(0,200,1,0) menuTitleLabel.Position = UDim2.new(0,14,0,0) menuTitleLabel.BackgroundTransparency = 1 menuTitleLabel.Text = "Rezy Hub - Menu" menuTitleLabel.TextColor3 = C.accent menuTitleLabel.TextSize = 13 menuTitleLabel.Font = Enum.Font.GothamBold menuTitleLabel.TextXAlignment = Enum.TextXAlignment.Left menuTitleLabel.ZIndex = 19 menuTitleLabel.Parent = menuTitleBar
local closeBtn = Instance.new("TextButton") closeBtn.Size = UDim2.new(0,30,0,30) closeBtn.Position = UDim2.new(1,-34,0,2) closeBtn.BackgroundColor3 = Color3.fromRGB(200,40,40) closeBtn.BackgroundTransparency = 0.8 closeBtn.Text = "X" closeBtn.TextColor3 = Color3.fromRGB(255,100,100) closeBtn.TextSize = 12 closeBtn.Font = Enum.Font.GothamBold closeBtn.AutoButtonColor = false closeBtn.ZIndex = 19 closeBtn.Parent = menuTitleBar corner(closeBtn,8) stroke(closeBtn,Color3.fromRGB(200,40,40),1,0.5)
closeBtn.MouseEnter:Connect(function() tw(closeBtn,quickIn,{BackgroundTransparency=0.4}) end) closeBtn.MouseLeave:Connect(function() tw(closeBtn,quickOut,{BackgroundTransparency=0.8}) end)
local dragBtn = Instance.new("TextButton") dragBtn.Size = UDim2.new(1,-40,1,0) dragBtn.BackgroundTransparency = 1 dragBtn.Text = "" dragBtn.ZIndex = 20 dragBtn.Parent = menuTitleBar
local isDragging,dragStart,startPos = false,nil,nil
dragBtn.InputBegan:Connect(function(i) if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then isDragging = true dragStart = i.Position startPos = menuFrame.Position end end)
dragBtn.InputEnded:Connect(function(i) if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then isDragging = false end end)
UIS.InputChanged:Connect(function(i) if isDragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then local d = i.Position - dragStart menuFrame.Position = UDim2.new(startPos.X.Scale,startPos.X.Offset+d.X,startPos.Y.Scale,startPos.Y.Offset+d.Y) end end)

local tabPanel = Instance.new("Frame") tabPanel.Size = UDim2.new(0,125,1,-44) tabPanel.Position = UDim2.new(0,6,0,38) tabPanel.BackgroundColor3 = C.tabBg tabPanel.BorderSizePixel = 0 tabPanel.ZIndex = 11 tabPanel.Parent = menuClip corner(tabPanel,12) stroke(tabPanel,C.borderDim,1.2,0.35)
local tll = Instance.new("UIListLayout") tll.Padding = UDim.new(0,5) tll.FillDirection = Enum.FillDirection.Vertical tll.HorizontalAlignment = Enum.HorizontalAlignment.Center tll.SortOrder = Enum.SortOrder.LayoutOrder tll.Parent = tabPanel
local tpad = Instance.new("UIPadding") tpad.PaddingTop = UDim.new(0,10) tpad.PaddingLeft = UDim.new(0,5) tpad.PaddingRight = UDim.new(0,5) tpad.Parent = tabPanel
local contentFrame = Instance.new("Frame") contentFrame.Size = UDim2.new(1,-143,1,-44) contentFrame.Position = UDim2.new(0,137,0,38) contentFrame.BackgroundColor3 = C.contentBg contentFrame.BorderSizePixel = 0 contentFrame.ZIndex = 11 contentFrame.Parent = menuClip corner(contentFrame,12) stroke(contentFrame,C.borderDim,1.2,0.35)

local tabDefs = {{name="Boost"},{name="Player"},{name="Visual"},{name="Settings"}}
local tabButtons,tabContents,activeTab = {},{},nil
for i,def in ipairs(tabDefs) do
    local btn = Instance.new("TextButton") btn.Name = def.name.."Tab" btn.Size = UDim2.new(1,0,0,36) btn.BackgroundColor3 = C.tabBg btn.BorderSizePixel = 0 btn.Text = "" btn.AutoButtonColor = false btn.LayoutOrder = i btn.ZIndex = 12 btn.Parent = tabPanel corner(btn,10)
    local btnS = stroke(btn,C.borderDim,1,0.6)
    local lbl = Instance.new("TextLabel") lbl.Size = UDim2.new(1,-16,1,0) lbl.Position = UDim2.new(0,8,0,0) lbl.BackgroundTransparency = 1 lbl.Text = def.name lbl.TextColor3 = C.textDim lbl.TextSize = 13 lbl.Font = Enum.Font.GothamSemibold lbl.TextXAlignment = Enum.TextXAlignment.Left lbl.ZIndex = 13 lbl.Parent = btn
    local ind = Instance.new("Frame") ind.Size = UDim2.new(0,3,0,0) ind.Position = UDim2.new(0,0,0.5,0) ind.AnchorPoint = Vector2.new(0,0.5) ind.BackgroundColor3 = C.accent ind.BorderSizePixel = 0 ind.ZIndex = 14 ind.Parent = btn corner(ind,2)
    tabButtons[def.name] = {button=btn,label=lbl,stroke=btnS,indicator=ind}
    local scroll = Instance.new("ScrollingFrame") scroll.Name = def.name.."Page" scroll.Size = UDim2.new(1,-10,1,-10) scroll.Position = UDim2.new(0,5,0,5) scroll.BackgroundTransparency = 1 scroll.BorderSizePixel = 0 scroll.ScrollBarThickness = 3 scroll.ScrollBarImageColor3 = C.accent scroll.ScrollBarImageTransparency = 0.4 scroll.Visible = false scroll.CanvasSize = UDim2.new(0,0,0,0) scroll.AutomaticCanvasSize = Enum.AutomaticSize.Y scroll.ZIndex = 12 scroll.Parent = contentFrame
    local cl = Instance.new("UIListLayout") cl.Padding = UDim.new(0,6) cl.HorizontalAlignment = Enum.HorizontalAlignment.Center cl.SortOrder = Enum.SortOrder.LayoutOrder cl.Parent = scroll
    local cp = Instance.new("UIPadding") cp.PaddingTop = UDim.new(0,6) cp.PaddingBottom = UDim.new(0,6) cp.PaddingLeft = UDim.new(0,4) cp.PaddingRight = UDim.new(0,4) cp.Parent = scroll
    tabContents[def.name] = scroll
end

local function switchTab(name) if activeTab == name then return end for n,d in pairs(tabButtons) do local a = (n==name) tw(d.button,smooth,{BackgroundColor3=a and C.tabActive or C.tabBg}) tw(d.label,smooth,{TextColor3=a and C.white or C.textDim}) tw(d.indicator,smooth,{Size=a and UDim2.new(0,3,0,18) or UDim2.new(0,3,0,0)}) d.stroke.Color = a and C.accent or C.borderDim d.stroke.Transparency = a and 0.15 or 0.6 tabContents[n].Visible = a end activeTab = name end
for name,d in pairs(tabButtons) do d.button.MouseEnter:Connect(function() if activeTab~=name then tw(d.button,quickIn,{BackgroundColor3=C.tabHover}) end end) d.button.MouseLeave:Connect(function() if activeTab~=name then tw(d.button,quickOut,{BackgroundColor3=C.tabBg}) end end) d.button.MouseButton1Click:Connect(function() switchTab(name) end) end

local function createToggle(parent,title,saveKey,callback)
    local f = Instance.new("Frame") f.Size = UDim2.new(1,0,0,40) f.BackgroundColor3 = C.card f.BorderSizePixel = 0 f.Parent = parent corner(f,8) stroke(f,C.borderDim,1,0.4)
    local pad = Instance.new("UIPadding") pad.PaddingLeft = UDim.new(0,10) pad.PaddingRight = UDim.new(0,10) pad.Parent = f
    local b = Instance.new("TextButton") b.Size = UDim2.new(0,50,0,24) b.Position = UDim2.new(1,-50,0.5,-12) b.BackgroundColor3 = C.toggleOff b.BorderSizePixel = 0 b.Text = "" b.AutoButtonColor = false b.ZIndex = 13 b.Parent = f corner(b,30)
    local ind = Instance.new("Frame") ind.Size = UDim2.new(0,20,0,20) ind.Position = UDim2.new(0,2,0.5,-10) ind.BackgroundColor3 = C.white ind.BorderSizePixel = 0 ind.ZIndex = 14 ind.Parent = b corner(ind,20)
    local l = Instance.new("TextLabel") l.Size = UDim2.new(1,-70,1,0) l.BackgroundTransparency = 1 l.Text = title l.TextColor3 = C.text l.TextSize = 13 l.Font = Enum.Font.GothamSemibold l.TextXAlignment = Enum.TextXAlignment.Left l.TextYAlignment = Enum.TextYAlignment.Center l.ZIndex = 13 l.Parent = f
    local toggled = false local fs = f:FindFirstChildOfClass("UIStroke")
    local function upd() if toggled then tw(b,quickIn,{BackgroundColor3=C.toggleOn}) tw(ind,quickIn,{Position=UDim2.new(1,-22,0.5,-10)}) tw(f,quickIn,{BackgroundColor3=C.cardHover}) if fs then tw(fs,quickIn,{Color=C.accent,Transparency=0.2}) end else tw(b,quickIn,{BackgroundColor3=C.toggleOff}) tw(ind,quickIn,{Position=UDim2.new(0,2,0.5,-10)}) tw(f,quickIn,{BackgroundColor3=C.card}) if fs then tw(fs,quickIn,{Color=C.borderDim,Transparency=0.4}) end end end
    b.MouseButton1Click:Connect(function() toggled = not toggled upd() if saveKey then SavedSettings[saveKey] = toggled SaveSettings() end if callback then callback(toggled) end end)
    f.MouseEnter:Connect(function() if not toggled then tw(f,quickIn,{BackgroundColor3=C.cardHover}) end end)
    f.MouseLeave:Connect(function() if not toggled then tw(f,quickOut,{BackgroundColor3=C.card}) end end)
    return {set=function(s,noCallback) toggled=s upd() if saveKey then SavedSettings[saveKey]=s SaveSettings() end if not noCallback and callback then callback(s) end end, get=function() return toggled end}
end

local function createInfoLabel(parent,text,color) local f = Instance.new("Frame") f.Size = UDim2.new(1,0,0,30) f.BackgroundColor3 = C.card f.BackgroundTransparency = 0.3 f.BorderSizePixel = 0 f.Parent = parent corner(f,8) local l = Instance.new("TextLabel") l.Size = UDim2.new(1,-16,1,0) l.Position = UDim2.new(0,8,0,0) l.BackgroundTransparency = 1 l.Text = text l.TextColor3 = color or C.textDim l.TextSize = 11 l.Font = Enum.Font.Gotham l.TextXAlignment = Enum.TextXAlignment.Left l.TextWrapped = true l.ZIndex = 13 l.Parent = f return l end

-- ============ TAB CONTENT ============

-- Boost Tab
local boosterToggle = createToggle(tabContents["Boost"], "Booster", "Booster", function(s) if s then EnableBooster() else DisableBooster() end end)

-- Player Tab
local antiRagdollToggle = createToggle(tabContents["Player"], "Anti Ragdoll", "AntiRagdoll", function(s) if s then EnableAntiRagdoll() else DisableAntiRagdoll() end end)
local hitboxToggle = createToggle(tabContents["Player"], "Hitbox Expander", "HitboxExpander", function(s) if s then EnableHitbox() else DisableHitbox() end end)
local adminSpammerToggle = createToggle(tabContents["Player"], "Admin Spammer", "AdminSpammer", function(s)
    if s then
        EnableAdminSpammer()
    else
        DisableAdminSpammer()
    end
end)

-- Visual Tab
local xrayToggle = createToggle(tabContents["Visual"], "X-Ray Optimizer", "XRayOptimizer", function(s) if s then enableOptimizer() else disableOptimizer() end end)
local baseEspToggle = createToggle(tabContents["Visual"], "Base Time ESP", "BaseTimeESP", function(s) TimeEspActive = s if not s then CleanupTimerESP() else LastUpdateTime=0 LastFullScan=0 TimerScanIndex=0 TimerDescendants={} end end)
local playerEspToggle = createToggle(tabContents["Visual"], "Player ESP", "PlayerESP", function(s) if s then EnablePlayerESP() else DisablePlayerESP() end end)

-- Settings Tab
local menuToggle = createToggle(tabContents["Settings"], "Show FPS/Ping", "ShowFPSPing", function(s) fpsLabel.Visible=s pingLabel.Visible=s sep1.Visible=s end)
local autoInjectStatusLabel = nil
local autoInjectToggle = createToggle(tabContents["Settings"], "Auto Inject", "AutoInject", function(s) if s then local ok = EnableAutoInject() if autoInjectStatusLabel then autoInjectStatusLabel.Text = ok and "✓ Saved to autoexec" or "✗ Not supported" autoInjectStatusLabel.TextColor3 = ok and Color3.fromRGB(80,255,120) or Color3.fromRGB(255,100,100) end if not ok then task.wait(0.1) autoInjectToggle.set(false,true) end else DisableAutoInject() if autoInjectStatusLabel then autoInjectStatusLabel.Text = "Removed" autoInjectStatusLabel.TextColor3 = C.textDim end end end)
autoInjectStatusLabel = createInfoLabel(tabContents["Settings"],HasFileSupport() and "Ready - writefile supported" or "✗ writefile not available", HasFileSupport() and Color3.fromRGB(80,200,120) or Color3.fromRGB(255,100,100))

switchTab("Boost")

-- ============ RESTORE SAVED SETTINGS ============
task.defer(function()
    task.wait(0.3)
    if SavedSettings.ShowFPSPing then menuToggle.set(true,true) fpsLabel.Visible=true pingLabel.Visible=true sep1.Visible=true else menuToggle.set(false,true) fpsLabel.Visible=false pingLabel.Visible=false sep1.Visible=false end
    if SavedSettings.AutoInject or IsAutoInjectEnabled() then autoInjectToggle.set(true,true) end
    if SavedSettings.Booster then boosterToggle.set(true) end
    if SavedSettings.AntiRagdoll then antiRagdollToggle.set(true) end
    if SavedSettings.HitboxExpander then hitboxToggle.set(true) end
    if SavedSettings.AdminSpammer then adminSpammerToggle.set(true) end
    if SavedSettings.XRayOptimizer then xrayToggle.set(true) end
    if SavedSettings.BaseTimeESP then baseEspToggle.set(true) end
    if SavedSettings.PlayerESP then playerEspToggle.set(true) end
end)

local menuOpen,animating = false,false
local function openMenu() if animating then return end animating = true menuOpen = true menuFrame.Visible = true menuFrame.BackgroundTransparency = 1 menuFrame.Size = UDim2.new(0,520,0,10) tw(menuFrame,TweenInfo.new(0.45,Enum.EasingStyle.Back,Enum.EasingDirection.Out),{Size=UDim2.new(0,520,0,390),BackgroundTransparency=0}) tw(arrow,smooth,{Rotation=180}) task.delay(0.45,function() animating = false end) end
local function closeMenu() if animating then return end animating = true menuOpen = false tw(menuFrame,TweenInfo.new(0.3,Enum.EasingStyle.Back,Enum.EasingDirection.In),{Size=UDim2.new(0,520,0,10),BackgroundTransparency=1}) tw(arrow,smooth,{Rotation=0}) task.delay(0.3,function() menuFrame.Visible = false animating = false end) end
topBarBtn.MouseButton1Click:Connect(function() if menuOpen then closeMenu() else openMenu() end end)
closeBtn.MouseButton1Click:Connect(closeMenu)

local frameCount,lastTick = 0,tick()
RunService.Heartbeat:Connect(function()
    frameCount = frameCount + 1 local now = tick()
    if now - lastTick >= 0.5 then local fps = math.floor(frameCount/(now-lastTick)) frameCount = 0 lastTick = now fpsLabel.Text = "FPS: "..fps fpsLabel.TextColor3 = fps>=50 and Color3.fromRGB(80,220,120) or fps>=30 and Color3.fromRGB(255,200,60) or Color3.fromRGB(255,80,80) end
    local ok,ping = pcall(function() return math.floor(StatsService.Network.ServerStatsItem["Data Ping"]:GetValue()) end)
    if ok then pingLabel.Text = ping.." ms" pingLabel.TextColor3 = ping<80 and Color3.fromRGB(80,220,120) or ping<150 and Color3.fromRGB(255,200,60) or Color3.fromRGB(255,80,80) end
    if TimeEspActive then local vc = 0 for src,td in pairs(ActiveLabels) do if vc >= 5 then break end vc = vc + 1 if not src or not src.Parent then td.Gui:Destroy() if TrackedTimerConnections[src] then TrackedTimerConnections[src]:Disconnect() TrackedTimerConnections[src]=nil end ActiveLabels[src]=nil else local bp = FindBasePart(src) if not bp or not IsFirstFloor(bp.Position) or not src.Text:match("%d+s") then td.Gui:Destroy() if TrackedTimerConnections[src] then TrackedTimerConnections[src]:Disconnect() TrackedTimerConnections[src]=nil end ActiveLabels[src]=nil end end end local ct = tick() if ct - LastFullScan >= FULL_SCAN_INTERVAL then LastFullScan = ct TimerDescendants = workspace:GetDescendants() TimerScanIndex = 0 end if #TimerDescendants > 0 then local ei = math.min(TimerScanIndex+SCAN_BATCH_SIZE,#TimerDescendants) for i = TimerScanIndex+1,ei do local v = TimerDescendants[i] if v and v:IsA("TextLabel") and not ActiveLabels[v] then local valid,bp = IsValidBaseTimer(v) if valid and bp then ActiveLabels[v] = Create3DTag(bp,v) end end end TimerScanIndex = ei if TimerScanIndex >= #TimerDescendants then TimerScanIndex = 0 end end else if next(ActiveLabels) then CleanupTimerESP() end end
    if PlayerEspActive then local mc = player.Character local mr = mc and mc:FindFirstChild("HumanoidRootPart") for p,data in pairs(PlayerEspObjects) do if data.Billboard and data.Billboard.Parent then for _,ch in ipairs(data.Billboard:GetChildren()) do if ch:IsA("TextLabel") and ch.Name == "DistLabel" and mr and p.Character then local tr = p.Character:FindFirstChild("HumanoidRootPart") if tr then ch.Text = math.floor((mr.Position-tr.Position).Magnitude).."m" end end end end if p.Character and not p.Character:FindFirstChild("RezyESP") then ApplyESPToPlayer(p) end end end
end)

task.spawn(function() while ScreenGui and ScreenGui.Parent do tw(titleLabel,glowTI,{TextColor3=C.accentGlow}) task.wait(1.8) tw(titleLabel,glowTI,{TextColor3=C.accent}) task.wait(1.8) end end)
task.spawn(function() local ms = menuFrame:FindFirstChildOfClass("UIStroke") if ms then while ScreenGui and ScreenGui.Parent do tw(ms,glowTI,{Color=C.accentGlow,Transparency=0.1}) task.wait(1.8) tw(ms,glowTI,{Color=C.accent,Transparency=0.25}) task.wait(1.8) end end end)

topBar.Position = UDim2.new(0.5,-210,0,-50) topBar.BackgroundTransparency = 1 task.wait(0.1)
tw(topBar,TweenInfo.new(0.6,Enum.EasingStyle.Back,Enum.EasingDirection.Out),{Position=UDim2.new(0.5,-210,0,6),BackgroundTransparency=0})

print("Rezy Hub v1.0 loaded - by https://t.me/liksi04")
